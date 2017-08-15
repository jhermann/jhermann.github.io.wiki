systemd is a system and service manager for Linux, compatible with SysV and LSB init scripts. systemd provides aggressive parallelization capabilities, uses socket and D-Bus activation for starting services, offers on-demand starting of daemons, keeps track of processes using Linux control groups, supports snapshotting and restoring of the system state, maintains mount and auto mount points and implements an elaborate transactional dependency-based service control logic.

In a nutshell, it tries to dominate the world as far as Linux systems are concerned. :wink: 

* [Project Home](https://freedesktop.org/wiki/Software/systemd/)
* [Wikipedia](https://en.wikipedia.org/wiki/Systemd)
* [Arch Linux Wiki](https://wiki.archlinux.org/index.php/Systemd)
* [Understanding systemd Units and Unit Files](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files) (DigitalOcean)
* ``man systemd.index``
* [systemd for Administrators, Part XX](http://0pointer.net/blog/projects/socket-activated-containers.html) – with links to previous parts.

## Units

* ``man systemd.unit`` – Unit configuration reference.
* ``man systemd.directives`` – Index of configuration directives (man page for each directive).
* Locations (Debian):
  * ``/lib/systemd/system/$UNIT.service``
  * ``/etc/systemd/system/$UNIT.service``
  * ``/etc/systemd/system/$UNIT.service.d/….conf``

### Pitfalls
* Unit files are *not* INI files (e.g. ``Exec*`` needs a backslash escape for line continuation)
* ``Exec*`` are **not** shell command lines (just *similar*), see [Command lines](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Command%20lines) in the man page
  * ``$var`` and ``${var}`` are different (the latter behaves like implicitly double-quoted)
  * Use ``$$`` to escape a dollar sign (e.g. for use with ``bash -c``)
  * ``%``, ``;``, ``\``, and quotes are also special
  * Consequently, ``ExecStartPre=/usr/bin/test -n "${FOO}"`` is wrong, because the quotes are passed literally to ``test`` – omit them, the ``${…}`` syntax already passes the variable as a single argument!

### Environment

* ``EnvironmentFile`` always trumps ``Environment``
* ``EnvironmentFile`` directives are read in order (i.e. later definitions win)
* Definitions in ``EnvironmentFile``s are read late (after the first service fork), thus do not show up in ``systemctl show``
* Prefer drop-in files containing ``Environment`` directives over ``EnvironmentFile`` (see directly above for one of the reasons why)
* Set global values via ``systemctl set-environment`` (visible to *all* units after a restart)

### Drop-ins
 * Go into ``/etc/systemd/system/$unit.service.d`` (Debian); that directory should never be empty!
 * Augment the unit definition that usually comes with a service package (or is installed by a CM tool)
 * To clear list-like settings (e.g. ``ExecStart``), first assign an *empty* value, then add your own entries.

## How-Tos

### Getting the Environment Settings for a Unit

Assuming you have no single quotes in the values of your variables,
this command copies them into the current process environment, 
e.g. for use by helper scripts.

```sh
eval $(systemctl show $unit -p Environment | \
       sed -re 's/^Environment=//' -e "s/=/='/g" \
            -e "s/\\s(\\S+=)/' \\1/g" -e "s/\$/'/")
```

### Changing a systemd Service Unit

The best way to change or augment the configuration of a systemd service is to use a ‘Drop-In’ file. For example, to increase the limit for open file handles above the system defaults, use this in a root shell:

```sh
unit=sentry-web

# Change max. number of open files for ‘$unit’…
mkdir -p /etc/systemd/system/$unit.service.d
cat >/etc/systemd/system/$unit.service.d/limits.conf <<'EOF'
[Service]
LimitNOFILE=8192
EOF

systemctl daemon-reload
systemctl restart $unit

# Check that the changes are effective…
systemctl cat $unit
let $(systemctl show $unit -p MainPID)
cat "/proc/$MainPID/limits" | egrep 'Limit|files'
```

### Persistent Journal

On Debian / Ubuntu: ``mkdir /var/log/journal``