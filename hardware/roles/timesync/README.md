# timesync

Installs, enables and configures an NTP daemon, either
[chrony](https://chrony-project.org/) (the default) or
[NTPsec](https://www.ntpsec.org/). Clock sources and polling behaviour are
described once, implementation-independently, under `timesync.common`, so
switching daemons does not mean rewriting the variables.

Requires a Debian or Ubuntu target and privilege escalation.

## Variables

Everything lives under the `timesync` dict, which has four branches:

- `server_implementation` picks the daemon.
- `common` holds `clock_sources`, the `pool` and `servers` lists of sources,
  and `defaults`, the polling behaviour applied to them. This is the branch
  most callers set.
- `chrony` and `ntpsec` hold what only that daemon supports. The branch for
  the daemon you did not pick is ignored. Under `chrony`, `conf` holds
  directives for the config file, and `defaults` holds fallbacks for
  chrony-only source options such as `xleave` and `maxsources`.

Each source is a dict with an `address`. Any option set on a source wins
over `common.defaults`, or over `chrony.defaults` for the chrony-only ones.

    ansible-doc -t role leegarrett.hardware.timesync

All settings share one nested dict, so overriding a single leaf requires
`hash_behaviour = merge`. Lists still replace the defaults rather than
extending them, so setting `pool` drops the default pools. Those are the
target distribution's vendor pools: `debian.pool.ntp.org` on Debian,
`ntp.ubuntu.com` with NTS on Ubuntu.

## Notes

- The role replaces the daemon's packaged config, so only the configured
  sources are used. On chrony it also removes Ubuntu's packaged pool sources.
- chrony defaults to `minsources 2`, so a host with a single source never
  updates its clock. Set `timesync.chrony.conf.minsources` to `null` to fall
  back to chrony's default of 1.
- Installing one daemon removes the other, as both provide `time-daemon`.

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.hardware.timesync
      vars:
        timesync:
          common:
            clock_sources:
              pool: null
              servers:
                - address: ntp1.example.org
                  nts: true
                - address: ntp2.example.org
                  nts: true
                  prefer: true
            defaults:
              maxpoll: 12
          chrony:
            conf:
              dhcp_source: false
```
