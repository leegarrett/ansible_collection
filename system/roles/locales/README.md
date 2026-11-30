# locales

Installs the `locales` package, writes `/etc/locale.gen` and runs
`locale-gen` when it changes.

Every locale from `/usr/share/i18n/SUPPORTED` and
`/usr/local/share/i18n/SUPPORTED` is listed, commented out unless enabled.
Otherwise `locales.postinst` appends the missing ones on every package
upgrade, which the next run would revert.

Supports Debian and Ubuntu hosts.

## Variables

`locales.enabled` is a list of lines to enable in `/etc/locale.gen`, in the
form `<locale> <charset>`. Locales not listed in `SUPPORTED` are added as
well. An empty list (the default) disables all locales.

    ansible-doc -t role leegarrett.system.locales

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.system.locales
      vars:
        locales:
          enabled:
            - C.UTF-8 UTF-8
            - en_US.UTF-8 UTF-8
```
