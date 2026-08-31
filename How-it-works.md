## Overview

This page explains the design. To use the extension you need none of it: see the
[README](https://github.com/hilman2/weewx-livedata#readme) for installing,
setting a URL, and reading the file from a page.

## The gap this fills

WeeWX renders its reports once per archive interval. Five minutes is the usual
setting, so a page built by a report shows a reading up to five minutes old.
That is the normal state of affairs and it is fine for almost everything a
report does.

It is not fine for a page someone is watching. A wind gust that arrived twenty
seconds ago should be on the screen.

The usual answers are MQTT, a websocket, or a small server at the station. All
three want something the station cannot always give: a broker to run, a port
open on a home connection, or a fixed address. This one posts outward instead.
Nothing has to reach the station.

## Where the readings come from

The service binds to `NEW_LOOP_PACKET`. Every packet updates a cache and is
offered to a posting thread, which decides whether enough time has passed since
the last post. Deciding it in the service would mean keeping the time of the
last post in two places.

The cache is `weewx.restx.CachedValues`, the same class the RESTful uploaders
use. It holds the last value seen for each observation, with the time it was
seen, rather than the last packet.

That distinction matters. A Vantage sends temperature in one packet and wind in
the next. A page fed from raw packets would show readings appearing and
vanishing every few seconds. A page fed from the cache sees all of them, each as
recent as it happens to be.

## Staleness

`get_packet()` takes a `stale_age`, and the default of 960 seconds is used here.
A reading not seen for sixteen minutes is left out of the file altogether.

This is what lets a page tell "no such sensor" from "that sensor has stopped".
An observation missing from `current` is one or the other, and both are true
statements about the station right now. An observation present with an old value
would be a lie.

## Why the file holds raw values

The body carries the numbers as the station measured them, with the unit system
they are in, and no formatting:

``` json
{
  "dateTime": 1788164045,
  "usUnits": 1,
  "current": {"outTemp": 68.2, "windSpeed": 0.0, "barometer": 30.008},
  "day": {"outTemp": {"min": 59.4, "max": 68.7}}
}
```

Formatted text would have to be formatted for someone. A station running two
reports, one metric and one US, would need two files. A page offering the reader
a choice of units could not offer it, because the choice was made before the
file was written.

Raw numbers make one file serve every report of a station, whatever units,
language and precision each of them renders in. The conversion table is already
published: `weewx.jsongenerator` writes it into `index.json`, so a page drawing
its charts from those files has everything it needs to convert a live reading
too.

`usUnits` says which system the numbers are in, `1` for US and `16` for METRICWX,
the same codes WeeWX uses everywhere else.

## The extremes

`day` carries the high and low so far today, for the observations named in the
`extremes` option. They come from two places.

On every archive record they are read from the daily summaries, which is the
moment those summaries are current. Between records they are raised from LOOP
packets, so a high reached thirty seconds ago is already in the file. The
database read costs two queries per name per archive record. The LOOP raising
costs nothing.

Set `extremes` to nothing and the `day` block is empty. A page that does not show
today's range should do that.

## What it costs

The body of a well equipped station is about 1.1 kB. At the default ten seconds
that is 8,600 posts and roughly 10 MB a day, out of the station and into one file
on the web space.

Two seconds instead of ten is 43,000 posts a day. Some shared hosts will not
have that, and it is worth knowing before setting it. The station itself does
not care: every LOOP packet updates the cache whatever the interval says, so the
cost is on the receiving end.

Posting happens on `RESTThread`, off the engine thread, with `max_backlog=1`. If
the web host is slow or unreachable the station does not wait, and a payload
that could not be sent is dropped rather than queued. The next one is ten seconds
away and more current anyway.

## What it does not do

No history. The file is a snapshot and each post replaces the last. Anything
older than the current reading comes from the archive files
`weewx.jsongenerator` writes, which is a different problem already solved.

No formatting, no labels, no translation. Those belong to whatever displays the
numbers.
