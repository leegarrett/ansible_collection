# firefox

Installs Firefox ESR on Debian and manages it system-wide: default prefs,
extensions installed from [addons.mozilla.org](https://addons.mozilla.org),
and optionally a hidden tab bar for use with a tab sidebar extension.

Canned presets (`adblock`, `privacy`, `poweruser`) bundle common prefs and
extensions. Anything set explicitly wins over them.

The role owns Firefox's `policies.json`. Per-profile changes only apply to
profiles in `~/.config/mozilla/firefox/` of the connecting user, which exist
once Firefox has been started. The role can also migrate a legacy `~/.mozilla`
there.

    ansible-doc -t role leegarrett.desktop.firefox

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.desktop.firefox
      vars:
        firefox:
          presets:
            - adblock
            - privacy
          prefs:
            browser.startup.homepage: https://www.debian.org
          extensions:
            # https://addons.mozilla.org/firefox/addon/sidebery/
            "{3c078156-979c-498b-8990-85f7987dd929}":
              slug: sidebery
              installation_mode: force_installed
```
