## Install

```sh
pip3 install --user -U pip
pip3 install --user -U nodeenv
mkdir -p ~/.local/nodeenvs && cd $_
nodeenv --node=8.9.0 --npm=5.5.1 ttystudio
cd $_
. bin/activate 
npm i -g ttystudio
ln -nfs ../.local/nodeenvs/ttystudio/bin/ttystudio ~/bin
cd
ttystudio --version
```