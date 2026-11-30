# systemd_link

Names network interfaces via
[systemd.link](https://www.freedesktop.org/software/systemd/man/latest/systemd.link.html)
files in `/etc/systemd/network/`. Changed files trigger a udev reload and a
`net` subsystem re-trigger, so interfaces are renamed by the end of the role.
An interface that is up may keep its old name until the next reboot.

Requires systemd and a running udevd.

## Variables

`systemd_link.links` is a dict keyed by the interface name. Each value holds
a `Match` dict of `[Match]` keys from `systemd.link(5)`. A `null` value skips
the interface, e.g. to drop one inherited from `group_vars`. It does not
remove a `.link` file written earlier.

    ansible-doc -t role leegarrett.network.systemd_link

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.network.systemd_link
      vars:
        systemd_link:
          links:
            uplink0:
              Match:
                PermanentMACAddress: "12:34:de:ad:be:af"
```
