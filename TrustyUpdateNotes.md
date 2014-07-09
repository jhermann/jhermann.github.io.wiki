# Upgrading Ubuntu to Trusty Tahr

Notes and links related to upgrading to and tweaking Ubuntu Trusty Tahr (14.04 LTS).

## Preparation
Since PPA and other custom packages are not tested for upgrading, and you have to re-add those PPAs after the upgrade anyway, I recommand to remove them before-hand. For example, any packages containing a Python virtualenv (cf. [dh-virtualenv](https://github.com/spotify/dh-virtualenv)) have a good chance of breaking the upgrade process!

To easily find them, you can do this:

```sh
apt-get install "apt-show-versions"
cd /etc/apt/
mkdir -p "sources.list.d-upgrade-save"
mv "sources.list.d"/* "sources.list.d-upgrade-save"
apt-get update
LANG="en_US.UTF-8" apt-show-versions | egrep -i "no.available.version"
```

What this does is disable all your custom APT sources (by moving them away), upgrading the DPKG database, and then lists all packages that have no installation source. Browse through that list (also save a copy somewhere), and remove everything or what you think should be removed.

```sh
# Clean out any custom packages (this will list them, and prompt you for approval)
apt-get remove $(LANG="en_US.UTF-8" apt-show-versions | egrep -i "no.available.version" | cut -f1 -d' ')
```

## Links
+ [Official Release Notes](https://wiki.ubuntu.com/TrustyTahr/ReleaseNotes)
* http://www.noobslab.com/2014/04/upgrade-to-ubuntu-1404-trusty-tahr-from.html
* http://www.webupd8.org/2014/04/10-things-to-do-after-installing-ubuntu.html
* http://smashingweb.info/things-to-do-after-installing-ubuntu-14-04-lts-for-perfect-desktop/
* https://lowtechlinux.wordpress.com/2014/04/19/ubuntu-trust-tahr-themes/
