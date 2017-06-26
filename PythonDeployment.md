[[PythonIndex]] · [[PythonTooling]]

## General
* [[Update / install pip|PythonHowto#update--install-pip]]

## OS Packaging
* https://github.com/Springerle/dh-virtualenv-mold/

### Using fpm
Packaging a current version of ``pip`` (using ``fpm 1.8.1``):

```sh
fpm -s python -t deb --iteration 1 --category contrib/python \
    --maintainer "$DEBFULLNAME <$DEBEMAIL>" \
    --python-bin python3 --python-obey-requirements-txt \
    --python-package-name-prefix python \
    --python-pypi "$PIP_INDEX_URL" --log INFO \
    pip
```