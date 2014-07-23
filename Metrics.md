## Talks'n Stuff
* https://www.usenix.org/conference/lisa13/working-theory-monitoring
* http://www.slideshare.net/quipo/monitoring-at-scale-intuitive-dashboard-design

* http://blog.dataloop.io/2014/04/26/collecting-metrics/


## Data Stores
### InfluxDB
* https://github.com/influxdb/influxdb (Go, MIT licensed)
  * HTTP API, SQL-like queries, plenty of client libs
  * CLI tools / Grafana, Tasseo / StatsD, CollectD, FluentD, Sensu
  * Uses LevelDB
  * https://github.com/influxdb/influxdb.org

DEB defaults:
* Config: `/opt/influxdb/shared/config.toml`
* Log: `/opt/influxdb/shared/log.txt`


## Alerting / Processing
* http://codeascraft.com/2013/06/11/introducing-kale/
  * https://github.com/etsy/skyline
  * https://github.com/etsy/oculus


## Dashboards

* https://github.com/grafana/grafana (Node.js, Apache 2.0)
* https://github.com/obfuscurity/tasseo (Ruby, 3-clause BSD)
* https://github.com/obfuscurity/dusk (Cubism/D3, Graphite only, Ruby, MIT)
  * https://github.com/square/cubism

