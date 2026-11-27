# timesync

Installs, enables and configures either [chrony](https://chrony-project.org/)
(the default) or [NTPsec](https://www.ntpsec.org/) as the NTP daemon on Debian
hosts. Installing one removes the other, as both conflict on `time-daemon`.

chrony gets its upstream sources from `/etc/chrony/sources.d/local.sources`.
A change there only reloads the sources and does not restart chronyd. Other
settings go to `/etc/chrony/conf.d/local.conf`. `/etc/chrony/chrony.conf`
is replaced by the packaged file with the Debian vendor pool commented out.
NTPsec is configured through `/etc/ntpsec/ntp.conf`.

## Variables

`timesync.common` applies to both implementations. `clock_sources.pool` and
`clock_sources.servers` are lists of hostnames. Set one to `null` to drop it.
Because of hash merging, lists replace the defaults rather than extending them.
`timesync.chrony.config` and `timesync.ntpsec.config` only apply to the
selected implementation.

    ansible-doc -t role leegarrett.hardware.timesync

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.hardware.timesync
      vars:
        timesync:
          server_implementation: ntpsec
          common:
            clock_sources:
              pool: null
              servers:
                - ntp.example.org
            minpoll: 4
            maxpoll: 12
```
