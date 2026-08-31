## Overview

WeeWX writes JSON into a directory. Everything on this page follows from that
one fact: whatever can read a URL can show the weather.

The work is nearly always the same three steps. Get the files somewhere the
browser can reach, fetch them, put the numbers on the page. What changes between
a WordPress site and an Astro build is only the third step.

## Step one: where the files go

WeeWX publishes with the FTP or rsync report, so `HTML_ROOT` and the report's
target decide where the files land. Three arrangements, in order of how little
trouble they are:

**Same origin, a subdirectory.** Publish to `.../public_html/weather/` on the
host that already serves your site. Fetch `'/weather/data/index.json'`. Nothing
else to configure, no CORS, and the browser treats it as part of your site.

**Same origin, behind a proxy.** The station publishes anywhere and the web
server maps a path onto it:

``` nginx
location /weather/ {
    alias /var/www/weewx/;
    add_header Cache-Control "no-store" always;
}
```

**Another origin.** The files sit on a different host from the page, which means
the browser will refuse the fetch unless that host says otherwise:

``` apacheconf
# .htaccess beside the JSON
Header set Access-Control-Allow-Origin "https://example.com"
```

Prefer the first. A cross origin setup adds a preflight request to every fetch
and one more thing that can break silently.

## Step two: fetch

The same in every stack:

``` js
const data = await (await fetch(base + '/data/index.json')).json();
```

Keep `base` in one place. It is the only thing that changes when the files move.

The conversion, polling and chart code is the same everywhere too, and it is on
[Building a page on WeeWX](Building-a-page-on-WeeWX). What follows is only how
each stack gets to that point.

## A page you already have

The smallest useful thing: a live temperature in a sentence.

``` html
<p>It is <span id="wx-temp">…</span> at the moment.</p>

<script>
const BASE = '/weather';
let U = null;

fetch(BASE + '/data/index.json')
  .then(r => r.json())
  .then(index => { U = index.units; tick(); setInterval(tick, 10000); });

async function tick() {
  const live = await (await fetch(BASE + '/live.json', {cache: 'no-store'})).json();
  const group = U.groups.outTemp;
  const from = U.systems[{1: 'US', 16: 'METRIC', 17: 'METRICWX'}[live.usUnits]][group];
  const to = U.report[group];
  const steps = from === to ? [1, 0] : U.convert[from][to];
  const value = live.current.outTemp * steps[0] + steps[1];
  document.getElementById('wx-temp').textContent =
    value.toFixed(1) + ' ' + U.labels[to].trim();
}
</script>
```

Two fetches and no dependencies. Everything larger is this with more elements.

## PHP

A server side include, so the number is in the HTML when it arrives and there is
no flash of an empty element:

``` php
<?php
function weewx_live($obs) {
    $live = json_decode(file_get_contents(__DIR__ . '/weather/live.json'), true);
    $index = json_decode(file_get_contents(__DIR__ . '/weather/data/index.json'), true);
    if (!$live || !$index) return null;

    $systems = [1 => 'US', 16 => 'METRIC', 17 => 'METRICWX'];
    $u = $index['units'];
    $group = $u['groups'][$obs] ?? null;
    if (!$group || !isset($live['current'][$obs])) return null;

    $from = $u['systems'][$systems[$live['usUnits']]][$group];
    $to = $u['report'][$group];
    $steps = ($from === $to) ? [1, 0] : $u['convert'][$from][$to];
    $value = $live['current'][$obs] * $steps[0] + $steps[1];

    return [sprintf($u['formats'][$to], $value), trim($u['labels'][$to]),
            $live['dateTime']];
}
?>
<?php [$value, $unit, $when] = weewx_live('outTemp'); ?>
<p>It is <?= $value ?> <?= $unit ?>,
   as of <?= date('H:i', $when) ?>.</p>
```

Read the files from the filesystem rather than over HTTP where you can. It skips
a round trip and works while the site is behind a login.

A page rendered this way is as old as the page cache, so add the JavaScript
above on top if it should keep counting.

## WordPress

A shortcode is about forty lines, and it belongs in a small plugin rather than
in the theme, so a theme update does not take it with it.

`wp-content/plugins/weewx-live/weewx-live.php`:

``` php
<?php
/*
Plugin Name: WeeWX live
Description: Shortcode for a live reading from a WeeWX station.
Version: 1.0
*/

function weewx_live_read() {
    /* Transient rather than a read per visitor. The station posts every ten
       seconds, so anything shorter buys nothing. */
    $cached = get_transient('weewx_live');
    if ($cached !== false) return $cached;

    $base = 'https://example.com/weather';
    $live = wp_remote_get($base . '/live.json', ['timeout' => 3]);
    $index = wp_remote_get($base . '/data/index.json', ['timeout' => 3]);
    if (is_wp_error($live) || is_wp_error($index)) return null;

    $out = [json_decode(wp_remote_retrieve_body($live), true),
            json_decode(wp_remote_retrieve_body($index), true)];
    set_transient('weewx_live', $out, 10);
    return $out;
}

function weewx_live_shortcode($atts) {
    $atts = shortcode_atts(['obs' => 'outTemp', 'stale' => 900], $atts);
    $read = weewx_live_read();
    if (!$read) return '';
    [$live, $index] = $read;

    if (time() - $live['dateTime'] > (int) $atts['stale']) {
        return '<span class="weewx-stale">' . esc_html__('no data', 'weewx-live') . '</span>';
    }

    $systems = [1 => 'US', 16 => 'METRIC', 17 => 'METRICWX'];
    $u = $index['units'];
    $obs = $atts['obs'];
    $group = $u['groups'][$obs] ?? null;
    if (!$group || !isset($live['current'][$obs])) return '';

    $from = $u['systems'][$systems[$live['usUnits']]][$group];
    $to = $u['report'][$group];
    $steps = ($from === $to) ? [1, 0] : $u['convert'][$from][$to];
    $value = sprintf($u['formats'][$to], $live['current'][$obs] * $steps[0] + $steps[1]);

    return '<span class="weewx-live" data-obs="' . esc_attr($obs) . '">'
         . esc_html($value . ' ' . trim($u['labels'][$to])) . '</span>';
}
add_shortcode('weewx', 'weewx_live_shortcode');
```

Then in any post or widget:

```
Right now it is [weewx obs=outTemp], with gusts to [weewx obs=windGust].
```

Two things worth keeping. The transient stops a busy page from fetching once per
visitor, and the `stale` check means a station that has gone offline shows
"no data" rather than yesterday's temperature presented as now.

## Node, and static site generators

Two different jobs, and it is worth being clear which one you are doing.

**Build time** suits figures that change slowly. Read `records.json` while
building and the numbers are baked into the HTML, with no fetch at all:

``` js
// astro.config or a data loader
export async function load() {
  const res = await fetch('https://example.com/weather/records.json');
  return {records: await res.json()};
}
```

Rebuild once a day and the aggregates are as current as the template that wrote
them.

**Runtime** suits live readings, which are stale before the build finishes.
Those stay a fetch from the browser, exactly as in the plain HTML above.

Mixing them is the usual answer: aggregates and chart scaffolding at build time,
live readings in the browser.

For a proxy in an Express app:

``` js
app.get('/weather/*', (req, res) => {
  res.set('Cache-Control', 'no-store');
  res.sendFile(path.join('/var/www/weewx', req.params[0]));
});
```

## Caching, and what breaks without it

The files sit at fixed URLs and their contents change. That is the one thing a
CDN and a browser will both get wrong if left alone.

| File | Header | Why |
|---|---|---|
| `live.json` | `Cache-Control: no-store` | a cached copy freezes the page |
| `data/*.json` | `no-store`, or a short max-age | rewritten every archive interval |
| `data/archive/` past days | `max-age=31536000, immutable` | never changes again |
| `records.json` | `max-age=3600` | written once a day |

``` apacheconf
<Files "live.json">
    Header set Cache-Control "no-store"
</Files>
<FilesMatch "^[a-z]+-raw-[0-9-]+\.json$">
    Header set Cache-Control "max-age=31536000, immutable"
</FilesMatch>
```

Without the first line the symptom is a page that works for one reader and shows
a fixed reading to everybody else, which is unpleasant to diagnose. `cache:
'no-store'` on the `fetch` handles the browser. The header handles everything
between you and it.

## Before you ship

* Fetch `live.php` in a browser. It must answer `POST only`, not its own source.
* Load the page with the station stopped. It should say so, not show a number.
* Load it on a second device on another network, which is where a missing CORS
  header or an absolute `file://` path shows up.
* Check `live.json` is not being cached: reload twice and watch `dateTime` move.
