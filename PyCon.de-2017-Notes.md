My cursory notes of the [PyCon.DE 2017](https://de.pycon.org/) talks I attended.

See also [[PyCon.de 2018 Notes]].

## Misc
 * https://de.pycon.org/schedule/
 * https://reinout.vanrees.org/weblog/tags/pycon.html
 * https://www.datacamp.com/community/tutorials/data-science-python-ide

## DS Workflow
 * http://holoviews.org/
 * https://github.com/dask/dask
 * https://github.com/statsmodels/statsmodels

## An Admin's Cornucopia
 * https://de.pycon.org/schedule/talks/an-admin-s-cornucopia-python-is-more-than-just-a-better-bash/
 * https://reinout.vanrees.org/weblog/2017/10/27/4-python-more-than-bash.html

## billiger.de Data Ingestion
 * Elasticsearch: No good (pythonic) client lib!?
   * Stick to the official client, es/elasticsearch are pretty much unmaintained
   * Bulk operations are a bit ‘nicer’

## Web Plugins
 * Standard setuptools entry points in a Django project
   * Iterate custom entry point to register apps and their URL space
 * With Django, use the built-in signalling
 * Signal from templates to call plugins, and render their additional (sanitized) markup

## Borg Backup
 * Bump it up the things-to-try list
 * It's Python, and seems to have a well-rounded feature set

## dask – Keynote Day #2
 * "Parallelize the Python Data Science Eco-System"
 * Look at it! Readily solves certain kind of problems that are hard in PySpark et al.
 * Some domains and tool integrations are mature, others are still experimental
 * Very nice diagnostics and workload visualizations (web UI), and notebook integration
 * API mimicry, in the best case just change some imports at the top of your code
 * Easy setup to get a local grid working, start a scheduler and some worker processes, done
 * Experimental stuff: ML integration, streamz, and more
 * Works with other frameworks, e.g. `xgboost`, and deploys them on the fly