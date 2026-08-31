## Overview

[`examples/weewxtest`](https://github.com/hilman2/weewx-livedata/tree/master/examples/weewxtest)
is a working page meant to be copied. It is running at
<https://evoftp.fs-sys.de/weewxtest/>.

Copy it, point it at your own files, restyle it. The parts that are tedious to
get right are already right, and the design is then legwork you can do in CSS
without touching a line of the script.

What it shows:

* current readings with today's high and low, and the age of the last one
  counting up
* four charts over day, week, month and year, with arrows back to the first
  reading the station ever took
* the figures of the whole record: rainfall, evaporation, the balance between
  them, the wettest day, the temperature extremes
* a switch between German and American English, which changes the words, the
  units, the number format, the date format, and where a week starts

One HTML file of 36 kB, one copy of ECharts, no build step, no framework, ES5
so an old tablet on a windowsill can display it.

## What is in it

```
index.html                                the page
skins/LiveTestRecords/skin.conf           the aggregates report
skins/LiveTestRecords/records.json.tmpl   the aggregates themselves
skins/LiveTestLang/skin.conf              the language report, English strings
skins/LiveTestLang/lang.json.tmpl         what a page needs to speak a language
skins/LiveTestLang/lang/de.conf           the German strings
```

Setting the reports up is in
[its README](https://github.com/hilman2/weewx-livedata/tree/master/examples/weewxtest).
Neither skin contains a line of markup.

## Making it yours

Four places, in the order you will want them.

**The charts.** One list at the top of the script. The names are the archive
group names, which `data/archive/index.json` lists:

``` js
var CHARTS = [
  {key: 'tempdew', groups: ['tempdew'],   text: 'charts_temp', lead: 'outTemp'},
  {key: 'baro',    groups: ['barometer'], text: 'charts_baro', lead: 'barometer'},
  {key: 'wind',    groups: ['wind'],      text: 'charts_wind', lead: 'windSpeed'},
  {key: 'water',   groups: ['rain', 'ET'], text: 'charts_water', lead: 'rain',
   bars: true}
];
```

A card can draw more than one group, which is how rain and evaporation share
one. `bars: true` sums into buckets and draws bars instead of a line, which is
what a total needs.

**The readings.** Another list. `span` draws the day's range under the value,
`peak` names a second observation to show beside it:

``` js
var ROWS = [
  {obs: 'outTemp',     span: true},
  {obs: 'outHumidity'},
  {obs: 'barometer',   span: true},
  {obs: 'windSpeed',   peak: 'windGust'},
  {obs: 'dayRain',     naming: 'rain'},
  {obs: 'radiation'}
];
```

No names here. Every reading is called whatever WeeWX calls it in the chosen
language.

**The languages.** One entry per language file you render:

``` js
var LANGS = [{code: 'de', label: 'Deutsch', locale: 'de-DE'},
             {code: 'en', label: 'English (US)', locale: 'en-US'}];
```

Adding French is a third report in `weewx.conf` with `lang = fr`, a
`lang/fr.conf` in the skin, and a line here. Nothing in the page changes.

**The look.** All of it is CSS custom properties at the top of the file. Colours,
spacing, the radius of a card, the dark and light palettes. The script never
touches presentation.

## What it demonstrates

Each of these is a decision that takes a while to arrive at, and the mechanics
are in [Building a page on WeeWX](Building-a-page-on-WeeWX).

**Windows on the calendar, not in seconds.** A past day runs midnight to
midnight, a month from the first to the first. The unit running now ends now,
because the rest of it has no readings. Where a week begins follows the
language.

**A tier chosen by point count.** A year asked for at the raw grid is 525,600
readings. The page takes the finest tier whose spacing keeps the window under
twenty thousand points.

**Totals as bars, in buckets that suit the span.** An hour for a day, three
hours for a week, a day for a month, a week for a year.

**Units decided in the browser.** Every number arrives raw and goes through the
conversion table in `index.json` on its way to the screen. The live readings,
the charts and the aggregates use the same table, which is why they cannot
disagree.

**Aggregates as numbers rather than answers.** `records.json` holds a row per
month and a row per day, and which one was the wettest is worked out in the
browser. See [Aggregates with Cheetah](Aggregates-with-Cheetah).

**Extremes that only appear once they mean something.** A station with one year
of readings has no wettest year, and one month of readings has no warmest month.
Each pair of rows appears when there are two rows to compare, so the panel fills
itself in as the record grows.

## What it does not use

**No `data-obs` markup.** The page draws its own rows, so it maps observations
to elements itself. A skin that already carries that markup, as `Horizon` does,
needs only the fetch loop.

**No build step and no framework.** If you want to bring one, everything here is
plain functions over plain data and will move across without a fight.
