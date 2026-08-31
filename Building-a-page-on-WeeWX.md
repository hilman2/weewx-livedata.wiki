## Overview

Everything a weather page shows is in a handful of JSON files that WeeWX writes
for you. This page is how to read them.

Nothing here is specific to a framework. It is `fetch` and arithmetic, so the
same twenty lines work in a plain HTML file, a Vue component, or a Node build
step. For putting that inside something that already exists, see
[Integrating into an existing site](Integrating-into-an-existing-site).

## The files

Point one report at a directory and this is what appears in it:

```
data/index.json                      the unit tables, and what plots exist
data/daytempdew.json                 one plot, one span, ready to draw
data/archive/index.json              what the archive holds and at what spacing
data/archive/tempdew-raw-2026-08-31.json
data/archive/tempdew-fine-2026-08.json
data/archive/tempdew-2026.json
live.json                            the current readings
records.json                         whatever you computed with Cheetah
```

`data/` comes from `weewx.jsongenerator`, `live.json` from this extension, and
`records.json` from a template you write. The name of the last one is yours.

Two ways to get a chart, and it is worth knowing which you want:

* **Period files** (`data/daytempdew.json`). One file per plot per span, holding
  the last day, week, month or year ending now. Simple, and each is ready to
  draw with no arithmetic. Switched off by default.
* **The archive** (`data/archive/`). The whole record, cut into files by day,
  month and year, on three grids. This is what lets a page step back to the
  first reading the station ever took. Costs one index lookup to work out which
  files a window needs.

Start with period files. Move to the archive when you want history.

## Reading the unit tables

`data/index.json` carries everything needed to turn a raw number into text a
reader understands:

``` js
const index = await (await fetch('data/index.json')).json();
const U = index.units;

U.groups.outTemp                  // "group_temperature"  the group it is in
U.report.group_temperature        // "degree_C"    what this report renders in
U.systems.US.group_temperature    // "degree_F"    what a US station measures in
U.convert.degree_C.degree_F       // [1.8, 32]     factor and offset
U.labels.degree_C                 // "°C"
U.formats.degree_C                // "%.1f"        how many decimals
```

Conversion is one multiplication and one addition:

``` js
function convert(value, from, to) {
  if (!from || !to || from === to) return value;
  const steps = U.convert[from] && U.convert[from][to];
  return steps ? value * steps[0] + steps[1] : null;
}

function places(unit) {
  const m = (U.formats[unit] || '').match(/%\.(\d+)f/);
  return m ? Number(m[1]) : 1;
}

function show(value, unit, locale) {
  const dp = places(unit);
  return value.toLocaleString(locale || 'en-US',
                              {minimumFractionDigits: dp,
                               maximumFractionDigits: dp})
       + ' ' + U.labels[unit].trim();
}
```

Note what this makes possible. The files never had to be rendered in the
reader's units. A page can offer a switch, and the switch costs nothing on the
server and re-renders no report.

## The current readings

``` json
{
  "dateTime": 1788164045,
  "usUnits": 1,
  "current": {"outTemp": 68.2, "windSpeed": 0.0, "barometer": 30.008},
  "day": {"outTemp": {"min": 59.4, "max": 68.7}}
}
```

`usUnits` says which system the raw numbers are in: `1` for US, `16` for METRIC,
`17` for METRICWX. Combine that with the tables to get a reading in whatever the
page wants:

``` js
const SYSTEM = {1: 'US', 16: 'METRIC', 17: 'METRICWX'};

function reading(live, obs) {
  const group = U.groups[obs];
  const system = U.systems[SYSTEM[live.usUnits]];
  const from = group && system && system[group];
  const to = group && U.report[group];
  const raw = live.current[obs];
  if (raw === undefined || !from || !to) return null;
  return {value: convert(raw, from, to), unit: to};
}
```

Poll it. Ten seconds matches the default posting interval, and `cache: no-store`
matters because the file sits at a fixed URL:

``` js
let latest = 0;

async function poll() {
  const live = await (await fetch('live.json', {cache: 'no-store'})).json();
  if (live.dateTime <= latest) return;      // nothing new since last time
  latest = live.dateTime;
  const t = reading(live, 'outTemp');
  if (t) document.querySelector('#outTemp').textContent = show(t.value, t.unit);
}

poll();
setInterval(poll, 10000);
/* A background tab stops its timers. Catch up when it comes forward. */
document.addEventListener('visibilitychange', function () {
  if (!document.hidden) poll();
});
```

Show the age of the reading, not only the reading. A station that has gone quiet
looks exactly like one on a calm day:

``` js
setInterval(function () {
  const age = Math.floor(Date.now() / 1000) - latest;
  document.querySelector('#age').textContent =
    age < 90 ? age + ' s ago' : Math.round(age / 60) + ' min ago';
}, 1000);
```

## A chart from a period file

Switch these on with `periods = true` in `[JSONGenerator]`. Each file holds
parallel arrays, one of timestamps and one of values, which is what keeps it
small:

``` json
{
  "name": "daytempdew",
  "start": 1788073200, "stop": 1788170400,
  "unit": "degree_C", "unit_label": "°C",
  "series": [
    {"obs_type": "outTemp", "label": "Outside Temperature",
     "plot_type": "line", "color": "#4282b4",
     "time": [1788073260, 1788073320],
     "values": [16.2, 16.1]}
  ]
}
```

Into anything that takes `[x, y]` pairs:

``` js
const plot = await (await fetch('data/daytempdew.json')).json();
const want = U.report[U.groups[plot.series[0].obs_type]];

const series = plot.series.map(function (s) {
  return {
    name: s.label,
    type: 'line',
    showSymbol: false,
    data: s.time.map(function (at, i) {
             return [at * 1000, convert(s.values[i], plot.unit, want)];
           }).filter(function (p) { return p[1] !== null; })
  };
});
```

`data/index.json` lists every plot under `plots`, with its name, group, title,
unit and observations, so a page can build its chart list out of the file
instead of hard coding one.

## A chart from the archive

The archive is three tiers of the same data. `data/archive/index.json` says what
exists:

``` json
{
  "interval": 3600, "fine_interval": 900,
  "first": 1787224500, "last": 1788165900,
  "groups": [
    {"name": "rain", "title": "Rain (hourly total)", "unit_label": "mm",
     "years": [2026],
     "intervals": {"2026": 3600},
     "fine_intervals": {"2026-08": 900},
     "raw_intervals": {"2026-08-31": 60, "2026-08-30": 60}}
  ]
}
```

The file names follow from the keys:

```
<group>-<YYYY>.json               a year, on the coarse grid
<group>-fine-<YYYY-MM>.json       a month, on the fine grid
<group>-raw-<YYYY-MM-DD>.json     a day, at the archive interval
```

Pick the finest tier that does not flood the browser. A year of raw readings at
one minute is 525,600 points, which no screen can show and every browser will
struggle with:

``` js
const MAX_POINTS = 20000;

function filesFor(index, name, from, to) {
  const g = index.groups.find(function (e) { return e.name === name; });
  if (!g) return [];
  const span = to - from;

  /* Finest first. Take the first tier whose spacing keeps the count sane, and
     the coarsest as a last resort so a window always gets something. */
  const tiers = [
    {keys: g.raw_intervals,  file: function (k) { return name + '-raw-' + k + '.json'; }},
    {keys: g.fine_intervals, file: function (k) { return name + '-fine-' + k + '.json'; }},
    {keys: g.intervals,      file: function (k) { return name + '-' + k + '.json'; }}
  ];
  for (let i = 0; i < tiers.length; i++) {
    const tier = tiers[i];
    const wanted = Object.keys(tier.keys).filter(function (k) {
      return touches(k, from, to);
    });
    if (!wanted.length) continue;
    const spacing = Math.max.apply(null, wanted.map(function (k) { return tier.keys[k]; }));
    if (span / spacing <= MAX_POINTS || i === tiers.length - 1) {
      return wanted.sort().map(tier.file);
    }
  }
  return [];
}

/* Does the day, month or year this key names overlap the window? */
function touches(key, from, to) {
  const parts = key.split('-').map(Number);
  const start = new Date(parts[0], (parts[1] || 1) - 1, parts[2] || 1);
  const end = new Date(start);
  if (parts.length === 3) end.setDate(end.getDate() + 1);
  else if (parts.length === 2) end.setMonth(end.getMonth() + 1);
  else end.setFullYear(end.getFullYear() + 1);
  return end / 1000 > from && start / 1000 < to;
}
```

An archive file carries no timestamps at all. The reading at position `i` was
taken at `start + i * interval`, which is why a day of readings is a few
kilobytes:

``` js
const points = [];
for (const name of filesFor(index, 'rain', from, to)) {
  const file = await (await fetch('data/archive/' + name)).json();
  file.series[0].values.forEach(function (v, i) {
    const at = file.start + i * file.interval;
    if (v !== null && at >= from && at <= to) {
      points.push([at * 1000, convert(v, file.unit, want)]);
    }
  });
}
points.sort(function (a, b) { return a[0] - b[0]; });
```

A `null` means no reading, not zero. Drop those rather than plotting them, or a
gap in the record becomes a line down to the floor.

## Rain is not a level

Rain and evaporation are totals over an interval, not a state. A line through
them joins the zeroes between two showers and draws a floor. Sum them into
buckets and draw bars:

``` js
function intoBuckets(points, seconds) {
  const totals = {};
  points.forEach(function (p) {
    const at = Math.floor(p[0] / 1000 / seconds) * seconds * 1000;
    totals[at] = (totals[at] || 0) + p[1];
  });
  return Object.keys(totals).map(function (at) { return [Number(at), totals[at]]; })
                            .sort(function (a, b) { return a[0] - b[0]; });
}
```

An hour suits a day view, three hours a week, a day a month, a week a year.
Summing before converting is safe for rain, whose conversion has a factor and no
offset. It would be wrong for a temperature.

## Windows on the calendar

If the page steps backwards through history, step on the calendar rather than in
seconds. A day of 86,400 seconds ending at a moving point puts one afternoon
next to another, a month of thirty days drifts, and the hour a clock change adds
pushes every window before it out of line.

``` js
function startOf(when, key, mondayFirst) {
  const d = new Date(when.getFullYear(), when.getMonth(), when.getDate());
  if (key === 'week') {
    const first = mondayFirst ? 1 : 0;
    d.setDate(d.getDate() - ((d.getDay() - first + 7) % 7));
  } else if (key === 'month') {
    d.setDate(1);
  } else if (key === 'year') {
    d.setMonth(0, 1);
  }
  return d;
}

function step(when, key, by) {
  const d = new Date(when.getTime());
  if (key === 'day') d.setDate(d.getDate() + by);
  else if (key === 'week') d.setDate(d.getDate() + 7 * by);
  else if (key === 'month') d.setMonth(d.getMonth() + by);
  else d.setFullYear(d.getFullYear() + by);
  return d;
}
```

Where a week begins is a property of the language, Monday in most of Europe and
Sunday in the United States, so a page that offers both has to move its week
windows when the language changes.

## Names and language

Hard coding "Outside Temperature" throws away everything WeeWX knows about
translation. Write the names out of a report instead, one file per language, and
fetch the one you want. That is
[a language file](Aggregates-with-Cheetah#a-language-file), and it is nine lines
of template.

## Caching

| File | Fetch with | Why |
|---|---|---|
| `live.json` | `cache: 'no-store'` | fixed URL, changes every few seconds |
| `data/*.json` | `cache: 'no-store'` | rewritten every archive interval |
| `data/archive/` for a finished day | anything | it will never change again |

`index.json` says which archive files are still being extended: `covered` gives
the last timestamp each one holds. Everything behind that is immutable and worth
caching hard.

## Things that will catch you

**The archive index groups are a list, not an object.** `groups.find(...)`, not
`groups[name]`.

**A plot group is not an observation.** `tempdew` is a group holding `outTemp`
and `dewpoint`. Look the unit up from the observation, not from the group name.

**Live readings are raw.** They are in the station's unit system, not the
report's. Skipping the conversion gives a page that shows 68 next to a °C label,
and it looks plausible enough to ship.

**An observation missing from `current` is deliberate.** It has not reported for
sixteen minutes. Show it as unavailable rather than as zero.

**`aggregate_interval` can be null.** A raw plot has no aggregation, and code
that divides by it will produce infinities rather than an error.
