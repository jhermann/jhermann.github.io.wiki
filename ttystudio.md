## Install

```sh
pip3 install --user -U pip
pip3 install --user nodeenv
mkdir -p ~/.local/nodeenvs && cd $_
nodeenv --node=6.11.0 --npm=5.0.3 ttystudio
cd $_
. bin/activate 
npm i -g ttystudio
ln -nfs ../.local/nodeenvs/ttystudio/bin/ttystudio ~/bin
cd
ttystudio --version
```