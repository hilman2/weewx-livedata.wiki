## Overview

`live.php` ships with the extension and needs no attention beyond putting it on
the web space. This page is for replacing it, in another language or on a host
that does not run PHP.

It is forty lines of work. The station has already done the hard part.

## What arrives

One `POST`, with a JSON body and two headers:

```
X-Timestamp: 1788164045
X-Signature: 6f3c1b...
```

The signature is `HMAC-SHA256(secret, timestamp . body)`, hex encoded, where the
timestamp is the header value as a string and the body is the raw bytes as sent.
Both ends hold the same secret and neither sends it.

## The five checks

In this order, refusing anything that fails:

1. **The method is POST.** A `GET` gets a short refusal, which is also how you
   check the file is being executed rather than served.
2. **Both headers are present.**
3. **The signature matches.** Recompute it and compare in constant time. In PHP
   that is `hash_equals`, in Python `hmac.compare_digest`, in Node
   `crypto.timingSafeEqual`. A plain `==` leaks how many leading characters were
   right, one request at a time.
4. **The timestamp is recent.** `live.php` allows two minutes either way. Without
   this, a signed post captured off the wire stays valid forever and can be
   replayed to freeze the page on an old reading.
5. **The body parses as JSON.** A page fetching a half written file should get a
   parse error from its own `fetch`, not a silent wrong answer.

Leaving out any of the first three makes the endpoint an open write to your web
space. Leaving out the fourth makes it a replayable one.

## Writing the file

Write to a temporary name and rename:

``` php
$tmp = $TARGET . '.' . getmypid() . '.tmp';
file_put_contents($tmp, $body);
rename($tmp, $TARGET);
```

A browser may be reading the old file at that moment. `rename` is atomic within
one filesystem, so a reader gets either the whole old file or the whole new one.
Writing in place gives it whatever had been flushed, which is how a page ends up
showing half a JSON document.

The process id in the temporary name keeps two posts that overlap from writing
the same scratch file.

## Writing your own

The whole of it, in outline:

``` python
body = request.body                       # raw bytes, not re-encoded
stamp = request.headers['X-Timestamp']
want = hmac.new(secret, stamp.encode() + body, hashlib.sha256).hexdigest()
if not hmac.compare_digest(want, request.headers['X-Signature']):
    return 403
if abs(time.time() - int(stamp)) > 120:
    return 403
json.loads(body)                          # raises if it is not JSON
tmp = target + '.tmp'
open(tmp, 'wb').write(body)
os.replace(tmp, target)
```

The one thing worth care is that the bytes signed are the bytes received. A
framework that parses the JSON and hands you a dictionary has already thrown
away the exact bytes, and re-encoding it will not reproduce them. Take the raw
body.

## Check that your host executes PHP

Where it does not, the file is served as text and the secret is on the open web
for anyone who guesses the URL.

Fetch the URL in a browser. It should answer `POST only`. If it answers with the
source of the file, stop and fix that before going further.

The same applies to any replacement. Whatever holds the secret must never be
readable.

## Rotating the secret

Change it in `weewx.conf` and in the endpoint, then restart WeeWX. There is no
handshake to redo and nothing cached. Posts signed with the old secret are
refused from the moment the endpoint has the new one, which is a few seconds of
a stale file and nothing worse.
