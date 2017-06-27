[[PythonIndex]] · [[PythonTooling]]

## General
* [[Update / install pip|PythonHowto#update--install-pip]]

## OS Packaging
* https://github.com/Springerle/dh-virtualenv-mold/

### Using fpm

Besides using [dh-virtualenv](https://github.com/spotify/dh-virtualenv), ``fpm`` is another way to distribute Python software as an OS package. It is a more light-weight way of (re-)packaging a Python artifact, since it creates DEBs that adhere to the Debian policy, and all dependencies are expected in additional packages (i.e. it creates a fitting ``Depends:``). 

If the packaged subject doesn't have too many dependencies, or those dependencies are already in the standard repositories, that is ok. Else you have to hunt them all down, and package them also. Which in turn can be one reason to use ``dh-virtualenv`` instead, since then it happens all in one go, and you also avoid possible version conflicts that can arise when each Python package has its own DEB counterpart.

As an example, this creates a DEB containing a current version of ``pipsi`` for *Python 3* 
(using [fpm 1.8.1](https://github.com/jhermann/priscilla/blob/master/fpm.sh)). Set ``DEBFULLNAME``, ``DEBEMAIL``, or ``PIP_INDEX_URL`` to use non-default values – the latter allows to use a local PyPI cache like *devpi* or *Artifactory*.

```sh
pkgname=pipsi
( umask 0022 && fpm \
    -s python -t deb --iteration 1 --vendor "Packaged with fpm" \
    --maintainer "${DEBFULLNAME}${DEBFULLNAME:+ }<${DEBEMAIL:-$USER@$HOSTNAME}>" \
    --python-bin python3 --python-pip pip3 --python-package-name-prefix python3 \
    --python-obey-requirements-txt --category contrib/python \
    --python-pypi "${PIP_INDEX_URL:-https://pypi.python.org/simple}" \
    --log INFO $pkgname )

dpkg-deb -c python3-$pkgname_*_all.deb
dpkg-deb -I python3-$pkgname_*_all.deb
```

The package metadata includes ``Depends: python3-click, python3-virtualenv``, which both are standard packages (at least on *Ubuntu Xenial*), so our job is done here.

Make sure to include ``-python-pip``, else ``easy_install`` is used. :scream:

