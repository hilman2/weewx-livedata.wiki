# Live readings with weewx-livedata

`weewx-livedata` sends current LOOP readings from WeeWX to `live.php` on your
web host. The endpoint writes `live.json`, which your page can fetch every few
seconds. The station only needs an outgoing connection.

Start with the [installation and usage instructions](https://github.com/hilman2/weewx-livedata#readme).

* [How it works](How-it-works) explains the LOOP cache, live file format, daily
  extremes and posting thread.
* [The endpoint contract](The-endpoint-contract) describes the signed request
  and the PHP receiver's checks.

Archive JSON belongs to WeeWX's JSON generator in 5.6. The live extension works
independently of it.
