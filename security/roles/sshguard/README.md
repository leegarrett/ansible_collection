# sshguard

Installs [SSHGuard](https://www.sshguard.net/) and templates
`/etc/sshguard/sshguard.conf`.

Supports Debian bookworm and newer.

## Variables

`sshguard.conf` is a dict of `sshguard.conf` options. Option names, types and
allowed values are validated. `BACKEND` is the backend name (e.g. `nft-sets`,
`firewalld`), not the full path to the `sshg-fw-*` executable.
`BLACKLIST_FILE` is a dict of `threshold` and `path`. Defaults match the
Debian package: the `nft-sets` backend, auth logs from the journal and the
packaged `/etc/sshguard/whitelist`. Unset options without a default are left
commented out.

    ansible-doc -t role leegarrett.security.sshguard

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.security.sshguard
      vars:
        sshguard:
          conf:
            BACKEND: firewalld
            BLACKLIST_FILE:
              threshold: 40
              path: /etc/sshguard/blacklist
            DETECTION_TIME: 86400
```
