# boot

Installs and configures the bootloader, either grub (the default) or
systemd-boot, and the initramfs generator, either dracut (the default) or
initramfs-tools. Installing one initramfs generator removes the other, as both
conflict on `linux-initramfs-tool`. Switching bootloaders does not remove the
previous one.

Tasks and templates are split per implementation, under
`tasks/{bootloader,initramfs-generator}/<implementation>.yaml` and
`templates/<implementation>/<target path>.j2`.

## Bootloaders

grub installs grub-efi-amd64 on EFI hosts and grub-pc otherwise, unless
`boot.loader.grub.platform` is set. `/etc/default/grub` is rendered from
`boot.loader.grub.config`, and `update-grub` is run on changes.

On EFI, grub installs to the ESP mounted at `/boot/efi` on its own. grub-pc
(legacy BIOS) cannot detect its target disk. `boot.loader.grub.install_devices`
is preseeded into debconf and `grub-install` is run on each device when it
changes. The default is the first disk in `ansible_facts.devices`, sorted by
name. This is only a guess: it picks the wrong disk on hosts with several
disks, and kernel device names are not stable across boots. Set it explicitly,
preferably to `/dev/disk/by-id/` paths, on such hosts.

systemd-boot gets installed into the ESP by its own postinst.
`loader.conf` is rendered from `boot.loader.systemd_boot.config`. Its mode is
not managed, as the ESP's vfat mount options determine it.
`/etc/kernel/cmdline` is only managed if `boot.loader.systemd_boot.cmdline`
is set, and all kernels are reinstalled into the ESP when it changes.

## initramfs generators

dracut is configured via `/etc/dracut.conf.d/90-ansible.conf`,
initramfs-tools via `/etc/initramfs-tools/conf.d/90-ansible.conf`. Changes
regenerate the initramfs of all installed kernels.

## Kernel modules

`boot.kernel.modules` lists kernel modules to load at boot. They are
written to `/etc/modules`, and loaded early from the initramfs via
`/etc/initramfs-tools/modules` or dracut's `force_drivers`. Both files are
fully managed, so entries not in the list are removed. If `null` (the
default), neither file is touched.

`boot.kernel.modprobe` maps module names to their parameters, written as
`options` lines to `/etc/modprobe.d/90-ansible.conf`. The initramfs is
regenerated on changes, as it carries a copy of `/etc/modprobe.d`.

`boot.kernel.blacklist` maps module names to `soft`, `hard` or `null`, written
to the same file. `soft` writes `blacklist <module>`, which only stops
automatic loading, e.g. by udev; explicit loads and dependencies still work.
`hard` writes `install <module> /bin/false`, which makes every load fail.
`null` drops the module. If both `modprobe` and `blacklist` are `null` (the
default), the file is not touched.

## Variables

Config dict keys are written verbatim, e.g. `GRUB_TIMEOUT` or `hostonly`. Set
a key to `null` to drop it. Because of hash merging, lists replace the defaults
rather than extending them.

    ansible-doc -t role leegarrett.system.boot

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.system.boot
      vars:
        boot:
          loader:
            grub:
              config:
                GRUB_TIMEOUT: 1
                GRUB_CMDLINE_LINUX_DEFAULT:
                  - quiet
                  - splash
          initramfs:
            dracut:
              config:
                hostonly: true
                compress: zstd
                add_dracutmodules:
                  - crypt
          kernel:
            modprobe:
              i915:
                enable_fbc: 1
            blacklist:
              pcspkr: soft
              nouveau: hard
```
