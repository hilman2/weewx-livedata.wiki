## Overview

`weewx.jsongenerator` writes the readings. It does not write "the wettest year",
"this August against the average August", or "how many frost days since we
started", because nobody can know in advance which of those you want.

Those you compute yourself, and the tool for it is a Cheetah template that
writes JSON instead of HTML. It needs no new generator, no Python, and no
extension. Every tag a report can use is available to it.

This is the only part of building a page where Cheetah comes into it. Live
readings and charts need none.

## The idea

A Cheetah template is a text file with holes in it. Nothing says the text has to
be HTML. This is a complete, working template:

```
#errorCatcher Echo
#encoding UTF-8
#set $out = {'rain_this_year': $year.rain.sum.raw,
             'unit': $getVar('unit.unit_type.rain')}
$jsonize($out)
```

Four lines, and the report writes:

``` json
{"rain_this_year": 638.28, "unit": "mm"}
```

`$jsonize` comes from `weewx.cheetahgenerator.JSONHelpers`, which is in the
default search list, so it is there in every skin with no configuration.

## Wiring it up

A skin holding nothing but this. `skins/MyFigures/skin.conf`:

``` ini
[CheetahGenerator]
    encoding = utf8

    [[ToDate]]
        [[[records]]]
            template = records.json.tmpl
            # One query per figure per row. Hold it to once a day.
            stale_age = 86400

[Generators]
    generator_list = weewx.cheetahgenerator.CheetahGenerator
```

The template goes next to it as `skins/MyFigures/records.json.tmpl`. The
generator drops the `.tmpl` and writes `records.json`.

Then a report in `weewx.conf`:

``` ini
[StdReport]
    [[MyFigures]]
        skin = MyFigures
        HTML_ROOT = public_html/weather
```

Restart WeeWX, or run the reports now to see it at once:

``` bash
weectl report run
```

## The spans you can ask about

Every one of these is a `TimespanBinder` and answers the same questions:

| Tag | Span |
|---|---|
| `$current` | the last record, not a span |
| `$latest` | the last record in a given binding |
| `$hour` | this hour so far |
| `$day` | today so far |
| `$yesterday` | the whole of yesterday |
| `$week` | this week so far |
| `$month` | this month so far |
| `$year` | this year so far |
| `$rainyear` | the rain year, which may not start in January |
| `$alltime` | the first record to the last |
| `$span(...)` | a window you define |

`$span` takes `time_delta`, `hour_delta`, `day_delta`, `week_delta`,
`month_delta`, `year_delta` and `boundary`, counted back from now:

```
$span($day_delta=30).rain.sum        the last thirty days
$span($year_delta=1).outTemp.avg     the last twelve months
```

## The questions you can ask

Append an observation and an aggregate: `$span.observation.aggregate`.

```
avg  count  diff  first  firsttime  last  lasttime  max  maxtime  min  mintime
sum  rms  not_null  exists  has_data  gustdir  vecavg  vecdir  tderiv
maxmin  maxmintime  minmax  minmaxtime  meanmax  meanmin
maxsum  maxsumtime  minsum  minsumtime
avg_ge(val)  avg_le(val)  max_ge(val)  max_le(val)  min_ge(val)  min_le(val)
sum_ge(val)  sum_le(val)
```

The `_ge` and `_le` family counts **days**, and takes a `ValueTuple` rather than
a bare number, which is what makes it unit safe:

```
$year.outTemp.min_le((0, 'degree_C', 'group_temperature'))
```

That is the number of frost days this year, and it stays right whether the
station measures in Celsius or Fahrenheit.

The full table with the exact meaning of each is in the
[WeeWX reference](https://weewx.com/docs/latest/reference/aggtypes/).

## Raw or formatted

```
$day.outTemp.max          "23.4°C"     formatted, with the label
$day.outTemp.max.raw      23.4         a number
$day.outTemp.max.format("%.2f")        your own format
$day.outTemp.max.convert("degree_F")   a different unit
```

**Write `.raw` into JSON.** The formatted form is a string with a label in it,
which the browser then has to parse back apart.

`.raw` is already in the unit the report renders in, so a report running with
`unit_system = metricwx` writes millimetres whatever the station measures in.
Say which unit that was, or the number means nothing:

```
#set $out = {'units': {'rain': $getVar('unit.unit_type.rain'),
                       'outTemp': $getVar('unit.unit_type.outTemp')}}
```

The page converts from there using the table in `index.json`. See
[Building a page on WeeWX](Building-a-page-on-WeeWX#reading-the-unit-tables).

**A missing figure is `None`, and `$jsonize` writes it as `null`.** Test for it
rather than shipping nulls, and a page then has one thing to check instead of
four.

## Walking the record

Any span yields the smaller spans inside it, and each of those is a full
`TimespanBinder` again:

```
$alltime.years    $year.months    $month.days    $day.hours
$year.seasons     $day.spans(interval=3600)      $day.records
```

So the whole record, month by month:

```
#for $y in $alltime.years
#for $m in $y.months
$m.dateTime.format("%Y-%m")  $m.rain.sum.raw
#end for
#end for
```

**Name loop variables something other than the tags.** `#for $year in ...`
shadows `$year` for the rest of the template, and the next loop over `$year.days`
then iterates the last year of the record rather than the current one. It is
silent and it took an afternoon to find.

## Numbers, not answers

The temptation is to write out "the wettest year". Write the rows instead and
let the page pick:

```
{"months": {"2026-08": {"rain_sum": 63.8, "temp_max": 36.0}}}
```

Which month was the wettest is three lines of JavaScript. Doing it that way
means a page can ask a question you had not thought of, without the template
being changed and without anything being regenerated. Adding "the driest
December" later costs nothing.

There is a size limit to this. Fourteen years of months is 168 rows and about
2 kB. Fourteen years of days is over five thousand rows, so write days only for
the span where a single day is still interesting, usually the current year.

## Cost, and stale_age

Every figure is a query. A template that writes four figures for 168 months runs
672 queries, and it runs on every report cycle unless you stop it:

``` ini
stale_age = 86400
```

The generator compares that against the age of the output file and skips the
template entirely, before the search list is even built. A month that has ended
never changes again, so once a day is generous.

Watch the report timing in the log. If `Generated 1 files for report MyFigures`
takes seconds rather than milliseconds, the template is asking too much.

Where a figure has to be current, split it: an expensive record file on
`stale_age`, and a small one without.

## Debugging

Run one report and read what it says:

``` bash
weectl report run --reports=MyFigures
```

**`#errorCatcher Echo` will hide your mistakes.** It turns an unknown name into
an empty string and an unknown attribute into a bare `.attr`, and neither is
logged anywhere. The only trace is a hole in the output:

``` json
{"generated": , "rain": 63.8}
```

A key with no value after it is the signature. Grep for it, or leave the error
catcher out while writing the template and put it in when it works.

**Check the output is JSON at all:**

``` bash
python3 -m json.tool public_html/weather/records.json
```

**A blank file usually means the template threw before the first output.** The
log has the traceback.

## Cookbook

### Months for the record, days for this year

The file behind the starter theme. Months are cheap, days are not, so only the
current year carries them:

```
#errorCatcher Echo
#encoding UTF-8
#set $out = {'generated': $current.dateTime.raw, 'units': {}, 'months': {}, 'days': {}}
#silent $out['units'].update({
    'rain': $getVar('unit.unit_type.rain'),
    'ET': $getVar('unit.unit_type.ET'),
    'outTemp': $getVar('unit.unit_type.outTemp')})
##
## Written once so a month and a day cannot drift apart.
#def figures($span)
#set $found = {}
#if $span.rain.sum.raw is not None
#silent $found.__setitem__('rain_sum', $span.rain.sum.raw)
#end if
#if $span.ET.sum.raw is not None
#silent $found.__setitem__('et_sum', $span.ET.sum.raw)
#end if
#if $span.outTemp.avg.raw is not None
#silent $found.__setitem__('temp_avg', $span.outTemp.avg.raw)
#silent $found.__setitem__('temp_min', $span.outTemp.min.raw)
#silent $found.__setitem__('temp_max', $span.outTemp.max.raw)
#end if
#return $found
#end def
##
#for $y in $alltime.years
#for $m in $y.months
#set $figs = $figures($m)
#if len($figs)
#silent $out['months'].__setitem__($m.dateTime.format("%Y-%m"), $figs)
#end if
#end for
#end for
##
#for $d in $year.days
#set $figs = $figures($d)
#if len($figs)
#silent $out['days'].__setitem__($d.dateTime.format("%Y-%m-%d"), $figs)
#end if
#end for
##
$jsonize($out)
```

### A language file

Nine lines that make a page speak whatever WeeWX speaks. Run the same skin once
per language, each report into its own directory, and the page fetches the one
it wants:

```
#errorCatcher Echo
#encoding UTF-8
#set $shown = ['outTemp', 'dewpoint', 'outHumidity', 'barometer',
               'windSpeed', 'windGust', 'rain', 'ET', 'radiation', 'UV']
#set $out = {'lang': $lang, 'labels': {}, 'units': {}, 'text': {}}
#for $obs in $shown
#silent $out['labels'].__setitem__($obs, $getVar('obs.label.' + $obs))
#silent $out['units'].__setitem__($obs, $getVar('unit.unit_type.' + $obs))
#end for
#silent $out['text'].update({
    'station': $station.location,
    'now': $gettext("Now"),
    'no_data': $gettext("no data")})
$jsonize($out)
```

`$gettext` looks each string up in the `[Texts]` section of `skin.conf`, and
`lang/de.conf` overrides it. Two reports, two directories:

``` ini
[[FiguresDe]]
    skin = MyFigures
    lang = de
    unit_system = metricwx
    HTML_ROOT = public_html/weather/lang/de

[[FiguresEn]]
    skin = MyFigures
    lang = en
    unit_system = us
    HTML_ROOT = public_html/weather/lang/en
```

The observation labels have to be in the skin's own `lang/<code>.conf`. WeeWX
looks them up per skin, and without them `$obs.label.outTemp` answers `outTemp`.
Copy the `[Labels]` section from a skin that ships with WeeWX.

### This month against every other one like it

The comparison people actually want. How does this August compare with the
Augusts before it?

```
#set $this = $month.rain.sum.raw
#set $same = []
#for $y in $alltime.years
#for $m in $y.months
#if $m.dateTime.format("%m") == $month.dateTime.format("%m") and $m.rain.sum.raw is not None
#silent $same.append($m.rain.sum.raw)
#end if
#end for
#end for
#set $out = {'this_month': $this,
             'same_month_average': sum($same) / len($same) if len($same) else None,
             'same_month_count': len($same)}
$jsonize($out)
```

### Days over a threshold

Counting days is a job the database already does, so do not loop:

```
#set $freezing = (0, 'degree_C', 'group_temperature')
#set $hot = (30, 'degree_C', 'group_temperature')
#set $out = {
    'frost_days': $year.outTemp.min_le($freezing).raw,
    'ice_days': $year.outTemp.max_le($freezing).raw,
    'summer_days': $year.outTemp.max_ge($hot).raw,
    'wet_days': $year.rain.sum_ge((1.0, 'mm', 'group_rain')).raw,
    'heating_degree_days': $year.heatdeg.sum.raw,
    'cooling_degree_days': $year.cooldeg.sum.raw}
$jsonize($out)
```

`heatdeg` and `cooldeg` are computed types. They exist whether or not the
station has ever heard of them.

### Extremes with the time they happened

`maxtime` and `mintime` come back as timestamps, which a page can format itself:

```
#set $out = {'record_high': {'value': $alltime.outTemp.max.raw,
                             'when': $alltime.outTemp.maxtime.raw},
             'record_low': {'value': $alltime.outTemp.min.raw,
                            'when': $alltime.outTemp.mintime.raw},
             'wettest_day': {'value': $alltime.rain.maxsum.raw,
                             'when': $alltime.rain.maxsumtime.raw}}
$jsonize($out)
```

`maxsum` is the largest daily total, not the largest single reading, which is
what "the wettest day" means to a reader.

### A wind rose

Sixteen sectors, counted out of the hourly records of the year:

```
#set $rose = [0] * 16
#set $total = 0
#for $d in $year.days
#set $dir = $d.windDir.avg.raw
#set $run = $d.windrun.sum.raw
#if $dir is not None and $run is not None
#silent $rose.__setitem__(int((($dir + 11.25) % 360) / 22.5), $rose[int((($dir + 11.25) % 360) / 22.5)] + $run)
#set $total = $total + $run
#end if
#end for
$jsonize({'sectors': $rose, 'total': $total, 'unit': $getVar('unit.unit_type.windrun')})
```

### Every year, one row

The shortest useful file there is, and enough for a "wettest year" panel:

```
#set $out = {}
#for $y in $alltime.years
#silent $out.__setitem__($y.dateTime.format("%Y"), {
    'rain': $y.rain.sum.raw,
    'temp_avg': $y.outTemp.avg.raw,
    'temp_max': $y.outTemp.max.raw,
    'temp_min': $y.outTemp.min.raw})
#end for
$jsonize({'years': $out, 'units': {'rain': $getVar('unit.unit_type.rain'),
                                   'outTemp': $getVar('unit.unit_type.outTemp')}})
```

## Cheetah in one page

What you need and nothing else:

| Directive | Does |
|---|---|
| `#set $x = ...` | assign |
| `#silent expr` | evaluate, write nothing |
| `#if` / `#else if` / `#end if` | branch |
| `#for $x in ...` / `#end for` | loop |
| `#def name($arg)` / `#end def` | a reusable block |
| `#return` | give a value back from `#def` |
| `##` | a comment, and it writes nothing |
| `#errorCatcher Echo` | swallow errors, see the warning above |
| `#encoding UTF-8` | say what the file is in |

The one thing that surprises people: a dictionary is a Python dictionary, but
`$out['key'] = value` is not valid Cheetah. Use `#silent $out.__setitem__(key,
value)`.

Anything you write outside a directive is output, including the newline after
it. `##` at the end of a line eats that newline, which is how a template full of
loops still produces one line of JSON.
