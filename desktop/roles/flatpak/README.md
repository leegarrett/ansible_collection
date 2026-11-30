# flatpak

Installs [flatpak](https://flatpak.org/) system-wide on Debian, adds a remote
([Flathub](https://flathub.org/) by default) and installs the given flatpaks
from it.

No GUI packages are installed by default. Set `flatpak.gui` to add the
desktop integration: the GNOME Software or KDE Discover backend and the
matching [XDG desktop portal](https://flatpak.github.io/xdg-desktop-portal/).

The `upgrade` entry point upgrades the listed flatpaks and removes unused
runtimes.

## Variables

    ansible-doc -t role leegarrett.desktop.flatpak

## Example

```yaml
- hosts: workstations
  roles:
    - role: leegarrett.desktop.flatpak
      vars:
        flatpak:
          gui: kde
          installed_runtimes:
            - org.signal.Signal
```
