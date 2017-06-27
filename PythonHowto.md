## Update / install pip

Read the [official installation documentation](https://pip.pypa.io/en/stable/installing/).


### Update pip with itself

In the following commands, use ``pip3`` and ``python3`` for the current language version
– but note only the ``pip3`` *command* is versioned, when used as a package name it is not.

Given a Python installation that has ``pip`` that knows about the ``--user`` option (e.g. pip 1.5.6),
you can get a current version installed into your user home by calling ``pip install --user -U pip``.

Test it with ``pip --version``, and if that doesn't work, try ``python -m pip --version`` (if only the latter works, ``~/.local/bin`` is missing from your path).

If you system pip is very old (*Ubuntu Precise* comes with 1.0), then see the next section.


### Install pip into a system that has none

Use [get-pip](https://pip.pypa.io/en/stable/installing/#installing-with-get-pip-py)
via ``python get-pip.py --user``, to not interfere with your OS package installation.
This is the least intrusive option, but also limited to your user account.

On Debian or similar, use ``apt-get python3-pip`` or ``apt-get python-pip``
– then see above on how to get a recent version.
Typically on MacOSX, ``easy_install pip`` is used after installing Python via Xcode (at least that was the case for Python2).

For a Python3.4+ installation, you might also try ``python3 -m ensurepip``.

### Some more details
If you want to be sure to call ``pip`` for a specific Python installation, use ``/path/to/python -m pip``.

“User site” is a concept implemented in Python's ``site.py``:
```sh
$ python3 -m site
sys.path = [
…
]
USER_BASE: '/home/jhe/.local' (exists)
USER_SITE: '/home/jhe/.local/lib/python3.5/site-packages' (exists)
ENABLE_USER_SITE: True
```
If enabled, the ``USER_SITE`` directory is added to ``sys.path``.
Note that disabling ‘global’ packages in a virtualenv (``no-global-site-packages.txt``) also includes those in the user site.

## Stupid Magic Tricks :smirk_cat: 
### Switch to Python in a Shell Script
When [something forces you to have a ``sh`` bang path](https://github.com/jordansissel/fpm/issues/1319), or you try to work around overly long bang paths. Might also come in handy for purposes of boot-strapping on the shell level, before running Python code.

```console
$ cat exec-magic.py 
#!/bin/sh
""":"
    echo "Hi, this is $SHELL!"
    exec /usr/bin/python3 "$0" "$@"

    Rest of the doc string, not seen by ``sh``.
"""
import sys
import textwrap

print("Hello from Python {}!".format(sys.version.split()[0]))
print(textwrap.dedent(__doc__.split('\n\n', 1)[1]).strip())
$ ./exec-magic.py 
Hi, this is /bin/bash!
Hello from Python 3.5.2!
Rest of the doc string, not seen by ``sh``.
```