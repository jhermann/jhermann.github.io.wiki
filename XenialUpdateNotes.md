# Upgrading Ubuntu to Xenial Xerus

Notes and links related to upgrading to and tweaking Ubuntu Xenial Xerus (16.04 LTS).
See also [Trusty Update Notes](https://github.com/jhermann/jhermann.github.io/wiki/TrustyUpdateNotes).

Links:

* [Official Release Notes](https://wiki.ubuntu.com/XenialXerus/ReleaseNotes)
* [Upgrade How-To](http://www.noobslab.com/2016/04/how-to-upgrade-to-ubuntu-1604-xenial.html) (Noobs LAB)


## After-Install Work
* CCSM
  * Install it :grinning: 
  * Activate "Put" in "Window Management"
* External checklists (decide yourself which points apply for you):
  * https://fixubuntu.com/
  * http://www.webupd8.org/2016/04/things-to-do-after-installing-ubuntu-1604-lts-xenial-xerus.html
  * https://itsfoss.com/things-to-do-after-installing-ubuntu-16-04/
  * https://sites.google.com/site/easylinuxtipsproject/first
* Add back any PPAs you had / you need (e.g. “ppa:git-core/ppa”).
* Use “apt install nautilus-dropbox” to install Dropbox.
* http://www.webupd8.org/search/label/appindicator


## How to Handle Gnome3 ‘Improvements’

gnome-terminal:

* [Set mouse double-click selection chars via magic incantations](http://unix.stackexchange.com/questions/290544/double-click-selection-in-gnome-terminal) (they castrated the settings dialog – ever heard of an "expert" mode?).
* Profile background images are gone.


## Trouble-Shooting

* To test your network connection:

        ping6 -w1 -I $(ifconfig | egrep "^(eth|enp)" | head -n1 | cut -f1 -d' ') ff02::1

   You'll see your link-local network neighborhood replying, if the NIC and cabling works.
* Check “resolv.conf” for proper DHCP data, otherwise call “dhclient -v” and make sure the DISCOVER requests are answered. If not, check your router / network setup.
* Desktop background cannot be changed anymore / doesn't display:

        gsettings set org.gnome.settings-daemon.plugins.background active true

  http://askubuntu.com/a/595465/207711
