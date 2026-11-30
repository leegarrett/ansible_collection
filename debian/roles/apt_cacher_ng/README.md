# apt_cacher_ng

Installs [apt-cacher-ng](https://www.unix-ag.uni-kl.de/~bloch/acng/), a
caching proxy for Debian-style package downloads, and writes
`/etc/apt-cacher-ng/acng.conf`. Changes restart the daemon.

Supports Debian. The packaged `zz_debconf.conf` is read after `acng.conf`, so
`Port`, `BindAddress`, `Proxy` and `CacheDir` set via `dpkg-reconfigure`
take precedence; it keeps all of them unset by default.

## Variables

`apt_cacher_ng.conf.acng_conf` is a dict of `acng.conf` keywords, sorted
alphabetically on output. The defaults reproduce the packaged settings plus
`Port`, `PassThroughPattern`, `DnsCacheSeconds`, `Offlinemode` and
`VerboseLog` at their built-in values. Nested dict keys are joined with `-`,
lists with spaces, booleans become `1`/`0`, and `null` leaves a keyword out:

```yaml
BindAddress: [localhost, 192.0.2.1]
Remap:
  debrep: file:deb_mirror*.gz /debian ; file:backends_debian
VerboseLog: false
```

renders as

```
BindAddress: localhost 192.0.2.1
Remap-debrep: file:deb_mirror*.gz /debian ; file:backends_debian
VerboseLog: 0
```

If `CacheDir` is changed, `RequiresMountsFor` in the systemd unit should be
adjusted as well.

    ansible-doc -t role leegarrett.debian.apt_cacher_ng

## Example

```yaml
- hosts: buildd
  roles:
    - role: leegarrett.debian.apt_cacher_ng
      vars:
        apt_cacher_ng:
          conf:
            acng_conf:
              BindAddress: [localhost, 192.0.2.1]
              Proxy: http://proxy.example.net:3128
```
