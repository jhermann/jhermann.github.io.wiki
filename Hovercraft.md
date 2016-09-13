# Hovercraft!

[Hovercraft!](https://github.com/regebro/hovercraft)
is a tool to make "impress.js" presentations from reStructuredText.
See its [documentation](https://hovercraft.readthedocs.org) for more.

Also see https://github.com/Springerle/hovercraft-slides.

## Installation on Trusty

```sh
sudo apt-get install python3.4-venv python3-setuptools python3-pkg-resources
mkdir -p ~/.local/virtualenvs; cd  ~/.local/virtualenvs
pyvenv-3.4 hovercraft; cd hovercraft
bin/pip install -U pip
bin/pip install hovercraft
ln -s ../.local/virtualenvs/hovercraft/bin/{hovercraft,watchmedo} ~/bin

```