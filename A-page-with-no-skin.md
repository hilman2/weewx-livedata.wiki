## Overview

`examples/weewxtest` in the repository is a single HTML file that shows a
station's current readings, its charts, and the figures of its whole record. No
template stands behind it and nothing is rendered into it. It is running at
<https://evoftp.fs-sys.de/weewxtest/>.

Setting it up is covered by
[its own README](https://github.com/hilman2/weewx-livedata/tree/master/examples/weewxtest).
This page is about why it is interesting.

## The four sources

Every number on the page arrives as JSON, and WeeWX writes all of it:

| File | Written by | How often | Size |
|---|---|---|---|
| `live.json` | this extension | 10 seconds | 1.1 kB |
| `data/archive/` | `weewx.jsongenerator` | archive interval | 200 files, 3.1 MB |
| `data/index.json` | `weewx.jsongenerator` | archive interval | 30 kB |
| `records.json` | a Cheetah template | daily | 2.1 kB |
| `lang/de/lang.json` | a Cheetah template | archive interval | 1.5 kB |

The page itself is 36 kB and its only dependency is a copy of ECharts beside it.

What that combination buys is independence. The page is a static file. It can be
moved to another host, put behind a CDN, or rewritten in another framework, and
none of that touches WeeWX. Equally, the reports can be reconfigured without
anyone editing the page.

## Aggregates from a Cheetah template

`records.json.tmpl` is a Cheetah template that writes JSON instead of HTML. It
needs no generator of its own, because every tag a report can use is available
to it:

```
#if $span.rain.sum.raw is not None
#silent $found.__setitem__('rain_sum', $span.rain.sum.raw)
#end if
```

The result is one row per month for the whole record, and one row per day for
the current year. Not answers, numbers. Which month was the wettest is worked
out in the browser.

That is the point. The station does not have to be told in advance which
questions will be asked. A page can add "the driest year" or "this August
against the average August" without a report being reconfigured or a file being
regenerated, because the numbers those questions need are already there.

Months are cheap: fourteen years is 168 rows. Days are not, so only the current
year carries them, which is the span where a single day is still worth naming.
The whole file is 2.1 kB and can be fetched on every page load.

It is expensive to build, one query per figure per row, so `stale_age = 86400`
in the skin holds it to once a day. A month that has ended never changes again.

Two independent paths through this arrive at the same figure, which is worth
knowing when a template like this is doing arithmetic on your behalf: summing
the day rows for August 2026 gives 63.83 mm, and so does the month row, and so
does the browser adding up the archive files.

## Choosing an archive tier

`weewx.jsongenerator` writes its archive in three tiers: raw readings for recent
days, a coarser grid for recent months, and a coarser one again per year.
`index.json` says which files exist and what spacing each of them has.

The page picks a tier by counting what it would have to load. It takes the
finest tier whose spacing keeps the window under twenty thousand points, and
falls back to the finest one if none does. Without this a year view asks for
525,600 raw readings, and the browser is busy for a while before drawing
something no screen can resolve.

## Units and language

Switching the page between German and American units changes no file on the
server and re-renders no report.

Each language is a separate report of the same skin, rendered into its own
directory with its own `lang` and `unit_system`. The file it writes says what
each observation is called, which unit it should be shown in, and the words the
page adds itself. Switching fetches the other file.

Converting is then a table lookup. `index.json` carries a factor and an offset
for every pair of units WeeWX knows, so `degree_C` to `degree_F` is one
multiplication and one addition, in the browser, with no server involved. The
live readings, the charts and the aggregates all go through the same table,
which is why they cannot disagree.

The number format follows too: `1.016,2` in German and `1,016.2` in English,
from `toLocaleString` and the decimal places WeeWX put in `index.json`.

## Calendar windows

A past day runs from midnight to midnight, a month from the first to the first,
a year from January. The unit running now ends now, because the rest of it has
no readings.

Doing this in seconds instead is tempting and wrong. A day of 86,400 seconds
ending at a moving point puts one afternoon next to another, a month of thirty
days drifts against the calendar, and the hour a clock change adds or removes
pushes every window before it out of line. Stepping on the calendar costs four
lines of `Date` arithmetic and none of that happens.

Where a week begins is a property of the language, Monday in German and Sunday
in American English, so switching language moves the week windows with it.

## Rain and evaporation

Both are totals, so they are drawn as bars rather than lines. A line through
rainfall joins the zeroes between two showers and draws a floor.

Evaporation costs no sensor. WeeWX computes `ET` in `StdWXCalculate` from
radiation, temperature, humidity and wind, and it is a column in the archive
like any other. Rain and evaporation are in the same unit, so they share one
chart on one axis, and the difference between them is the figure a garden
actually asks for.

## What it does not use

No `data-obs` markup. The page draws its own rows, so it maps observations to
elements itself. A skin that already carries that markup, as Horizon does, needs
only the fetch shown in the
[README](https://github.com/hilman2/weewx-livedata#using-it-from-a-page).

No build step and no framework. It is written in ES5 so that an old tablet on a
windowsill can display it.
