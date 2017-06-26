[[PythonIndex]] · [[PythonTooling]]

## General
* [[Update / install pip|PythonHowto#update--install-pip]]

## OS Packaging
* https://github.com/Springerle/dh-virtualenv-mold/

### Using fpm
Packaging a current version of ``pipsi`` for *Python 3* 
(using [fpm 1.8.1](https://github.com/jhermann/priscilla/blob/master/fpm.sh)):

```sh
pkgname=pipsi
( umask 0022 && fpm \
    -s python -t deb --iteration 1 --vendor "Packaged with fpm" \
    --maintainer "${DEBFULLNAME}${DEBFULLNAME:+ }<${DEBEMAIL:-$USER@$HOSTNAME}>" \
    --python-bin python3 --python-package-name-prefix python3 \
    --python-obey-requirements-txt --category contrib/python \
    --python-pypi "${PIP_INDEX_URL:-https://pypi.python.org/simple}" \
    --log INFO $pkgname )

dpkg-deb -c python3-$pkgname_*_all.deb
dpkg-deb -I python3-$pkgname_*_all.deb
```

