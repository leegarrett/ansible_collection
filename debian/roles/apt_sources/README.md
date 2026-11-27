# apt_sources

Configures the Debian main, security and backports repositories as deb822
files in `/etc/apt/sources.list.d/` (`debian-main.sources`,
`debian-security.sources`, `debian-backports.sources`) and runs `apt update`
when they change.

`/etc/apt/sources.list.d/debian.sources`, written by the installer and by
`apt modernize-sources`, is removed, as it duplicates these repositories
and a differing `Signed-By` makes apt refuse to run. `/etc/apt/sources.list`
is emptied rather than removed, because python-apt (and thus
unattended-upgrades) recreates it
([#1109842](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1109842)).

Supports Debian only. Facts must be gathered.

## Variables

`apt_sources` holds one dict per repository: `main_repo`, `security_repo`
and `backports_repo`. Each has `enabled`, `types`, `uris`, `suites`,
`components` and `signed_by`, matching the deb822 fields. `uris` is a list
of dicts with `protocol`, `domain` and `path`. All suites are built from
`apt_sources.release`, which defaults to the host's release; set it to the
next codename to dist-upgrade. With `hash_behaviour = merge`, overriding a
single key keeps the other defaults, but a list such as `uris` is replaced
as a whole. `ca-certificates` is installed when any URI uses https.

Setting `apt_sources.proxy` (e.g. to an
[apt-cacher-ng](https://www.unix-ag.uni-kl.de/~bloch/acng/) URL) writes it
to `/etc/apt/apt.conf.d/01proxy` and switches the default URIs from https
to http, as apt-cacher-ng can't cache https. The default URIs are built
from `apt_sources.defaults.protocol` and `apt_sources.defaults.domain`.

    ansible-doc -t role leegarrett.debian.apt_sources

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.debian.apt_sources
      vars:
        apt_sources:
          proxy: http://acng.example:3142
          backports_repo:
            enabled: false
```
