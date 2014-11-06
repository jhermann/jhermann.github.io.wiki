# Upgrading Ubuntu to Trusty Tahr

Notes and links related to upgrading to and tweaking Ubuntu Trusty Tahr (14.04 LTS).

Links:

* [Official Release Notes](https://wiki.ubuntu.com/TrustyTahr/ReleaseNotes)
* [Upgrade How-To](http://www.noobslab.com/2014/04/upgrade-to-ubuntu-1404-trusty-tahr-from.html) (Noobs LAB)
* https://fixubuntu.com/


## Preparation
**Make a backup.** The minimum is essential data in your home, and `/etc`. But if you're not stupid or a danger seeker, you do a regular backup of those anyway.

Since PPA and other custom packages are not tested for upgrading, and you have to re-add those PPAs after the upgrade anyway, I recommend to remove them before-hand. For example, any packages containing a Python virtualenv (cf. [dh-virtualenv](https://github.com/spotify/dh-virtualenv)) have a good chance of breaking the upgrade process!

To easily find them, you can do this:

```sh
apt-get install "apt-show-versions"
cd /etc/apt/
mkdir -p "sources.list.d-upgrade-save"
mv "sources.list.d"/* "sources.list.d-upgrade-save"
apt-get update
LANG="en_US.UTF-8" apt-show-versions | egrep -i "no.available.version"
```

What this does is disable all your custom APT sources (by moving them away) and reflecting that in the database, and then lists all packages that have no installation source. Browse through that list (also save a copy somewhere), and remove everything or what you think should be removed.

```sh
# Clean out any custom packages (this will list them, and prompt you for approval)
apt-get remove $(LANG="en_US.UTF-8" apt-show-versions | egrep -i "no.available.version" | cut -f1 -d' ')
```

**Did I mention backups?**

## Things To Do After Upgrading
The following web resources prove useful – read them and take what you deem proper for your system.

* [10 Things To Do After…](http://www.webupd8.org/2014/04/10-things-to-do-after-installing-ubuntu.html) (Web Upd8)
* [Things To Do After…](http://smashingweb.info/things-to-do-after-installing-ubuntu-14-04-lts-for-perfect-desktop/) (Smashing Web)
  * `Pepper Flash Player` tip for `Chromium`; also how to get `Chrome`
* [The Best Themes…](https://lowtechlinux.wordpress.com/2014/04/19/ubuntu-trust-tahr-themes/) – “*Ambiance Crunchy Blue*” ♥


## Other Notes
* If you're a fan of `Avant Window Navigator` ([AWN](https://launchpad.net/awn/)), that's not really supported (yet).
* Font package names now start with `fonts-*` instead of `ttf-*`. You might want to get rid of the transitional packages (`ttf-*`), if any are left.
* If the new *Locally Integrated Menus* (LIM) don't work, try to (re-)install the `appmenu` packages: `appmenu-qt`, `appmenu-qt5`, `indicator-applet-appmenu`, `indicator-appmenu`.
* `ffmpeg` is replaced by `avconf`; that can be changed by using the right PPA, if you're unhappy with it.
* To avoid missing “Thunderbird Lightning” reminders, activate the `Window Rules` plugin in CCSM, and add an `Above` or `Maximized` rule as follows: `(class=Thunderbird) & (title=Reminder)`. This will bring any reminder to your attention, which *is* annoying (not so much for `Maximized`), but then that's the point. I'd rather have Lightning use desktop notifications, but I found no option to do so (while new mail announcements *can* generate notifications).

## More Reading Material
* [Ubuntu 14.04 wows through subtlety](http://www.techrepublic.com/article/ubuntu-14-04-wows-through-subtlety/) – Nice write-up of the new features (e.g. `Super-W` filter as you type).