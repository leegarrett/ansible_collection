# logitech_g502

Installs [ratbagd](https://github.com/libratbag/libratbag) and writes a udev
hwdb entry to `/etc/udev/hwdb.d/71-mouse.hwdb` that advertises the DPI
settings of Logitech G502 mice (Proteus Spectrum, HERO and HERO SE) to
libinput. On change, the hwdb is rebuilt and input devices are re-triggered.

Supports Debian.

## Variables

`logitech_g502.dpi` is the list of `MOUSE_DPI` entries in the form
`<dpi>@<polling rate in Hz>`, defaulting to the systemd hwdb values. Setting it
replaces the default list. `logitech_g502.default_dpi` marks one of them as
the default and must be in `dpi`, so set it whenever `dpi` is overridden.

    ansible-doc -t role leegarrett.hardware.logitech_g502

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.hardware.logitech_g502
      vars:
        logitech_g502:
          dpi:
            - 400@1000
            - 800@1000
            - 1600@1000
          default_dpi: 800@1000
```
