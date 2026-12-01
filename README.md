# Arch Linux Recovery

![Arch Linux Recovery](media/banner.png)

A recovery environment for Arch Linux, based on [CachyOS's recovery](https://github.com/CachyOS/cachyos-recovery). It is a self-contained UKI with a text menu. It boots from the systemd-boot menu as "Arch Linux Recovery", also when the system itself does not.

## Features

- Pick a snapshot from a list with Snapper's number, date and description, newest first.
- Boot a snapshot with any of its kernels. Changes to `/` are gone after a reboot. In a desktop session with libnotify, a notification offers the rollback.
- Roll back to a snapshot. It replaces the current `/`, which is then deleted.
- Chroot into the installed system for repairs.
- Unlocks a LUKS-encrypted root with its password.
- Built on your system from the installed packages and the running kernel. pacman keeps it up to date.
- Takes about 65 MB on the ESP.

The recovery works on `/` only. `/home`, `/var/log` and the package cache stay as they are.

## Requirements

- UEFI with systemd-boot and unified kernel images
- Btrfs with the subvolumes `@`, `@home`, `@log` and `@pkg`
- the ESP at `/boot`
- mkinitcpio
- Snapper, ideally with [snap-pac](https://archlinux.org/packages/extra/any/snap-pac/) for a snapshot before and after every pacman transaction

With archinstall: keep the defaults and set "Btrfs snapshots" to Snapper. To add Snapper later:

```bash
sudo pacman -S snapper
sudo snapper -c root create-config /
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
sudo pacman -S snap-pac
```

## Install

From the [AUR](https://aur.archlinux.org/packages/cachyos-recovery):

```bash
yay -S cachyos-recovery
```

After a kernel update and reboot, the next package install or update rebuilds the recovery with the new kernel.

## Limits

- FIDO2 and TPM2 unlocking are not supported.
- The keyboard layout comes from `XKBLAYOUT` in `/etc/vconsole.conf` (set by `localectl set-x11-keymap`), otherwise it is US.
- After a rollback to a snapshot taken before this package was installed, pacman no longer updates the recovery. Install the package again.
- A rollback deletes the kernels and UKIs of other Linux installations on the same ESP.

## Bugs

Open an issue here, not at CachyOS.

## License

[GPL-3.0-or-later](LICENSE), like upstream.
