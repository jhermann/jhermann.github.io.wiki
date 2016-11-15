## Resources

- [The golang.org Documentation](https://golang.org/doc/), especially [How to Write Go Code](https://golang.org/doc/code.html)
- [Go Bootcamp](http://www.golangbootcamp.com/book/) (eBook, HTML)
- [18F.gov Go Development Environment Standardization Guide](https://pages.18f.gov/dev-environment-standardization/languages/go/){.external-link}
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

## Essential Tools

* [gvm](https://github.com/moovweb/gvm)
* [gorun](https://launchpad.net/gorun)