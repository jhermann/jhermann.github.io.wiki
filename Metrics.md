## Overview / Other Lists
* https://github.com/monitoringsucks
* https://www.bigpanda.io/monitoringscape/
* https://github.com/kahun/awesome-sysadmin#monitoring

## Specs

* http://metrics20.org/spec/
* https://github.com/RichiH/OpenMetrics/
* http://opentracing.io/ [[Distributed Tracing]]
* https://github.com/b/statsd_spec
* https://github.com/vektra/logging-fields

## Talks'n Stuff
* http://codahale.com/codeconf-2011-04-09-metrics-metrics-everywhere.pdf
* http://likens.us/deploying-influxdb-to-replace-graphite.html
* http://blog.dataloop.io/2014/04/26/collecting-metrics/
* http://dieter.plaetinck.be/monitorama-pdx-metrics20.html
* https://speakerdeck.com/obfuscurity/the-state-of-open-source-monitoring
* https://gist.github.com/bf4/8552465

* [Metrics 2.0 & Graph-Explorer](https://vimeo.com/87194301) (02/2014)
* https://www.usenix.org/conference/lisa13/working-theory-monitoring
* http://www.slideshare.net/quipo/monitoring-at-scale-intuitive-dashboard-design
* https://www.icinga.org/icinga/icinga-2/why-icinga-2/

## Collection
* StatsD, collectd, …
* https://github.com/BrightcoveOS/Diamond (Python, MIT)
  * Graphite + [pluggable handlers](https://github.com/BrightcoveOS/Diamond/wiki/Handlers)
  * 1k hosts, 3M points / min
* http://github.hubspot.com/bucky/ (webapp performance @ browser)

## Data Stores
### InfluxDB
* https://github.com/influxdb/influxdb (Go, MIT licensed)
  * HTTP API, SQL-like queries, plenty of client libs
  * Multiple protocols, **including Carbon** (i.e. Graphite)
  * CLI tools / Grafana, Tasseo / StatsD, CollectD, FluentD, Sensu
  * Uses LevelDB
  * [GitHub](https://github.com/influxdb/influxdb.org), [Google Group](https://groups.google.com/forum/#!forum/influxdb), [Freenode](irc://irc.freenode.net/#influxdb)
* https://github.com/influxdb/telegraf
* https://github.com/influxdata/kapacitor

DEB defaults:
* Config: `/opt/influxdb/shared/config.toml`
* Log: `/opt/influxdb/shared/log.txt`


## Events / Error Aggregation
* https://github.com/Dieterbe/anthracite
* https://github.com/getsentry/sentry
* http://www.timesketch.org/screenshots


## Alerting / Processing
* https://hekad.readthedocs.org/en/latest/ (Go)
* https://github.com/yahoo/egads (Java) – Extendible Generic Anomaly Detection System
* https://github.com/influxdata/kapacitor (Go)
* [StreamAlert: Real-time Data Analysis and Alerting](https://github.com/airbnb/streamalert) (Python, Airbnb)

* http://codeascraft.com/2013/06/11/introducing-kale/
  * https://github.com/etsy/skyline (Python, MIT)
  * https://github.com/etsy/oculus (Ruby, MIT)
* https://github.com/eleme/banshee (Go + JS, MIT)
* https://github.com/etsy/411 (PHP + JS, MIT)
* https://github.com/yext/revere (Go, Graphite, MIT)

* https://github.com/wayfair/Graphite-Tattle (LAMP + Graphite|Ganglia)
* https://github.com/vimeo/graph-explorer
* https://github.com/blue-yonder/tsfresh (Python) – Time series feature extraction.

## Dashboards

* https://github.com/grafana/grafana (Browser/JS, Apache 2.0)
* https://github.com/obfuscurity/tasseo (Ruby, 3-clause BSD)
* https://github.com/obfuscurity/dusk (Cubism/D3, Graphite only, Ruby, MIT)
  * https://github.com/square/cubism
* https://github.com/hakobera/influga (Node.js, MIT; designed for InfluxDB)
* https://github.com/facette/facette (Go, BSD, InfluxDB, **ALPHA**)