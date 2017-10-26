My cursory notes of the [PyCon.DE 2017](https://de.pycon.org/) talks I attended.

## Misc
 * https://de.pycon.org/schedule/
 * https://www.datacamp.com/community/tutorials/data-science-python-ide

## DS Workflow
 * http://holoviews.org/
 * https://github.com/dask/dask
 * https://github.com/statsmodels/statsmodels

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