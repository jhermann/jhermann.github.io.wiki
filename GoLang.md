## Resources

- [The golang.org Documentation](https://golang.org/doc/), especially [How to Write Go Code](https://golang.org/doc/code.html)
- [Go Bootcamp](http://www.golangbootcamp.com/book/) (eBook, HTML)
- [18F.gov Go Development Environment Standardization Guide](https://pages.18f.gov/dev-environment-standardization/languages/go/)
- [Awesome Go](https://github.com/avelino/awesome-go#awesome-go)
- [“The Go Language Gophers” PPA](https://launchpad.net/~gophers/+archive/ubuntu/go)


## Blogs / Articles

- [Managing a Go Environment in Ubuntu](https://larry-price.com/blog/2015/01/18/managing-a-go-environment-in-ubuntu) (2015-01) – Using `gpm`.
- [Using Gvm With Golang in Your Development Workflow](http://www.ascent.io/blog/2014/03/11/gvm-with-golang/) (2014-03) – Using `gvm pkgset`.

## Installing the Debian Packages

To install the relevant packages on *Xenial* giving you version 1.6.2,
use this command:

```sh
apt install golang-go golang-go.tools
```

To get a recent version on *Jessie* (1.6.2 instead of 1.3.3):

```sh
test -f /etc/apt/sources.list.d/jessie-backports.list || \
    cat >/etc/apt/sources.list.d/jessie-backports.list \
        "deb http://reposrv-bap01.server.lan/repository/debian/debian.org/debian jessie-backports main"
apt -qq update
apt install -t jessie-backports golang-go
```

The tools are not backported and can be installed from
[golang/tools](https://github.com/golang/tools)
using “go get”.

Also see [Golang on Debian Wheezy](http://www.extellisys.com/articles/golang-on-debian-wheezy) on how to do a developer installation of Go, and organize your code into projects


## Using the Go Version Manager

There are two reasons to use *gvm* instead of the distro's version: Go
version requirements of some projects, and dependency sets. The *Go
Version Manager* (gvm) allows you to install several golang versions
into your home directory, and switch between them and their associated
GOROOTs at will. *gvm* package sets isolate different sets of dependency
versions and give them a name, similar to Python virtualenvs.


### Installing gvm

Use the following commands to install the
[go version manager](https://github.com/moovweb/gvm#gvm) into
`~/.local/gvm` (also changes `~/.bashrc`). This is tested on
*Ubuntu LTS (Xenial)*, but should work on any recent *Linux*.

```sh
gvm_version=master # you may use a tag like "1.0.22" instead

# Install OS level dependencies (see the GVM README for other distros)
sudo apt-get install curl git mercurial make binutils bison gcc build-essential

# Install GVM
cd /tmp
curl -sOSL "https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer"
view gvm-installer # give the "gvm-installer" script a short review
bash gvm-installer "$gvm_version" "$HOME/.local"
. ~/.local/gvm/scripts/gvm

# Install bootstrapping version, alternatively you could do…
#   sudo apt-get install golang
#   export GOROOT_BOOTSTRAP=$(ls -1d /usr/lib/go-[0-9]* | tail -n1)
gvm install "go1.4" -B
gvm use "go1.4"
export GOROOT_BOOTSTRAP=$GOROOT

# List available go *release* versions
gvm listall | egrep 'go[.0-9]+$'
```

Then use “`gvm install go‹version› --with-build-tools --with-protobuf`”
to select a specific *go* version for installation, afterwards
“`gvm list`” should show that version as available. Call
“`gvm use go‹version› --default`” to activate it permanently, and check
with “`go version`” that you got it. The go trees are stored in
`~/.local/gvm/gos/go‹version›`.

To get a listing of all the environment variables that GVM touches
(after “`gvm use`”), call this command:

    set | grep -i gvm | grep -v '_ERROR=' | egrep '^[_A-Z]+='

Go versions can be given an alias name:

    gvm alias create 1.7 go1.7.3


### Managing your GOPATH

The easiest way to use some application is of course “go get …”. When
you want to apply changes, just call this command in the cloned
project's root directory, which adds it to the active `GOROOT` tree
using a symlink:

    gvm linkthis [‹package-path›]

If you don't add a specific package path, the base name of the working
directory is used.

Here's a concrete example of compiling and installing the binary for
[kubernetes-incubator/bootkube](https://github.com/kubernetes-incubator/bootkube)…

```sh
git clone "https://github.com/kubernetes-incubator/bootkube.git"
cd bootkube/
gvm linkthis $(git remote get-url origin | sed -re 's~(^https://|^git@|.git$)~~g' -e 's~:~/~')
make
make install
bootkube version
```

You can then copy the resulting “bootcube” binary to “\~/bin” or even
other machines (with the same or a similar enough platform), or package
it using “fpm”.

### Working with Package Sets

To create and use a local package set in your project's workdir, use this:

```sh
gvm pkgset create --local
gvm pkgset use --local
gvm pkgenv -o
```


## Packaging golang Applications

### Debian Packaging Documentation

- [Debian Go Packaging](http://pkg-go.alioth.debian.org/packaging.html)
  (*pkg-go* team @ [Alioth](https://alioth.debian.org/))
- [Creating a Debian package of a Go project](http://verbally.flimzy.com/creating-a-debian-package-of-a-go-project/)
  (Blog, 2015-03)

### Debian Packaging Tools

- For *applications*, i.e. typical statically linked Go binaries, the simplest way is to just use `fpm`
  ([example build script](https://github.com/uniqush/uniqush-push/blob/master/build/build-uniqush-push.sh)).
- [dh-golang](https://github.com/tianon/debian-dh-golang)
  is a *debhelper* add-on for packaging software written in Go,
  compliant to the Debian policy manual.
- [Debian/dh-make-golang](https://github.com/Debian/dh-make-golang)
  is a tool to automatically create *Debian packaging projects* for Go
  *packages / libraries* (i.e. is a scaffolding tool just like
  *dh-make*). Its goal is to automate away as much of the work as
  possible when creating a Debian package for a Go library package.
  Read the [intro blog post](https://people.debian.org/~stapelberg/2015/07/27/dh-make-golang.html)
  of the *pkg-go* team.


## Essential Tools

* [gvm](https://github.com/moovweb/gvm)
* [gorun](https://launchpad.net/gorun)