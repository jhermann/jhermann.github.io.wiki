[[PythonIndex]] · [[PythonTooling]]

# Python Essential Packages

*Extra batteries…* See also [Awesome Python](https://github.com/vinta/awesome-python#awesome-python)
and https://github.com/jhermann/rudiments#other-packages.

## General Purpose

 * For *templating* use [Jinja2](http://jinja.pocoo.org/), unless you have compelling reasons for another choice (and there are many); [pystache](https://github.com/defunkt/pystache) can be used for pure logic-less templates.
 * [Arrow](http://arrow.readthedocs.org/en/latest/) – Better dates and times for Python. See also [pendulum](https://github.com/sdispater/pendulum).


## Terminal Applications

 * [Click](http://click.pocoo.org/) or else stdlib's [argparsse](https://docs.python.org/3/library/argparse.html). ``click`` keeps simple use cases easy (just provide some function annotations), but also provides effortless bash completion, composability of CLI tools using it, and an extensive API for more complex scenarios. ``argparse`` is the current stdlib weapon of choice, if you want to avoid extra dependencies.


## Web Applications

 * [HTTP Requests](http://python-requests.org/) (for Humans) – This is *the* Python package that everyone uses for working with HTTP on the client side.
