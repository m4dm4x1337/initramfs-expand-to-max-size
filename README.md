# initramfs-expand-to-max-size

## Description

### Expand a cloned encrypted Debian or Ubuntu system to its target disk

`initramfs-expand-to-max-size` is an `initramfs-tools` package that expands a
cloned encrypted Debian or Ubuntu system to use the full capacity of its
target disk. It runs before the normal system boot, while the affected file
systems are still unmounted.

The package was developed for the
[Debian/Ubuntu Encrypted Image Builder](https://github.com/m4dm4x1337/debian-ubuntu-encrypted-image-builder).
The image builder creates portable disk images with encrypted `/boot`, root,
swap, and home storage. These images can be kept small for faster creation,
download, copying, and re-encryption. After such an image has been written to
a larger USB drive, SSD, or hard disk, this package can expand its storage
stack to the available device size during boot.

This is not a general-purpose automatic partition resizer. The implementation
is intentionally designed for the partition and LVM layout described below.

## Compatibility

The package and its automatic boot-time expansion have been tested with every
supported Debian suite from Jessie through Forky and every supported Ubuntu
suite from Trusty through Resolute.

The expansion path uses established `initramfs-tools`, cryptsetup, GPT fdisk,
LVM, and e2fsprogs interfaces and closely follows the expansion function in
`initramfs-admin`. Compatibility with future Debian and Ubuntu releases is
expected as long as the required encrypted storage layout and these
command-line and initramfs interfaces remain compatible.

## Expansion Process

The initramfs script expands the storage layers in this order:

1. Extend physical partition 3 to the end of the disk.
2. Extend the LUKS1 or LUKS2 mapping to the new partition size.
3. Extend the LVM physical volume inside the LUKS container.
4. Assign all free extents to the last allocated logical volume.
5. Check and extend the ext2, ext3, or ext4 file system on that volume.

In images produced by the associated image builder, the last allocated
logical volume is normally the home volume. The package does not select a
logical volume by the name `root` or `home`; it selects the LV with the
highest allocated segment on the physical volume.

If the encrypted partition already occupies the available disk space, the
script exits without changing the storage layout.

## Required Storage Layout

**Do not use this package with a different layout without first auditing and
adapting the source code. Always create and verify a complete backup.**

The expected disk uses a hybrid GPT/MBR partition table with this structure:

```text
NAME              TYPE   PURPOSE
sdb               disk
|-sdb1            part   BIOS boot partition
|-sdb2            part   EFI System Partition mounted at /boot/efi
`-sdb3            part   LUKS container
  `-crypto-disk   crypt  LVM physical volume
    |-crypto-root lvm    Root file system, including /boot
    |-crypto-swap lvm    Swap
    `-crypto-home lvm    Home file system and last allocated LV
```

The implementation requires:

* the LUKS container to be physical partition 3;
* partition 3 to be the last physical partition on the disk;
* the compatible BIOS boot and EFI partition arrangement shown above;
* LVM directly inside the LUKS container;
* the intended resizable LV to contain the last allocated LVM segment;
* an ext2, ext3, or ext4 file system on that LV; and
* a usable cryptroot key file in the initramfs metadata.

The volume group and logical volume names do not have to be `crypto`, `root`,
`swap`, and `home`.

The script reconstructs the hybrid MBR entries for partitions 1, 2, and 3
while extending the GPT partition. An arbitrary GPT, MBR, LUKS, or LVM layout
must not be assumed to be compatible merely because its individual storage
layers use supported formats.

## Encrypted Boot Requirement

The expansion script unlocks the LUKS container with the cryptroot key file
embedded in the initramfs. It therefore rejects configurations whose
cryptroot metadata specifies `key=none`.

Embedding an unlocking key in an initramfs is appropriate only when the
initramfs itself is protected. The image builder stores `/boot`, including the
kernel and initramfs, inside the encrypted LUKS container. Do not copy a LUKS
key into an initramfs stored on an unencrypted `/boot` partition.

## Boot Parameters

The package is enabled by default after installation. Its behavior can be
controlled with the `expand-to-max-size=` kernel command-line parameter:

| Value | Behavior |
| --- | --- |
| `yes`, `true`, `1`, `auto`, or an empty value | Expand automatically when unused disk space is available. |
| `ask` | Show the detected disk and require the user to type uppercase `YES`. |
| `force` | Run the complete storage-layer checks even when the partition already uses the maximum size. |
| `no`, `false`, or `0` | Disable expansion for this boot. |

Any other value disables the script and produces a warning.

To disable automatic expansion persistently, add the following parameter to
`GRUB_CMDLINE_LINUX` in `/etc/default/grub` and regenerate the GRUB
configuration:

```text
expand-to-max-size=no
```

## Logging

The script prints a compact status during boot and writes detailed command
output to:

```text
/run/initramfs/expand-to-max-size.log
```

The file is stored in the temporary initramfs file system and is not preserved
across a reboot unless it is copied elsewhere before boot continues.

## Safety Notes

Partition-table changes and file-system resizing can destroy all data if the
operation is interrupted, used with an unsupported layout, or affected by
failing hardware. Maintain a tested backup on a separate device.

The automatic path intentionally performs the operation without interactive
confirmation. Use `expand-to-max-size=ask` when a manual confirmation is
preferred, or disable the package until expansion is required.

The file-system check is read-only and does not repair detected damage. If it
finds an error, repair the file system manually before retrying the expansion.
If the physical partition was already extended before a later step failed,
boot once with `expand-to-max-size=force` to resume the remaining storage-layer
checks and expansion steps.

Do not power off or reset the system while an expansion is running. If an
operation fails, inspect the initramfs log before attempting another resize.

## Installation

Run the administrative commands in this guide from a root shell.

Install the local Debian package with:

```bash
apt-get install ./initramfs-expand-to-max-size_1.0_all.deb
```

Package installation regenerates all existing initramfs images. Reboot after
installation to run the expansion check.

## Related Projects

* [Debian/Ubuntu Encrypted Image Builder](https://github.com/m4dm4x1337/debian-ubuntu-encrypted-image-builder)
  creates the encrypted disk layout for which this package was designed.
* [initramfs-admin](https://github.com/m4dm4x1337/initramfs-admin) provides an
  interactive early-boot interface for inspecting, shrinking, expanding, and
  re-encrypting compatible systems.
* [initramfs-admin-grub-menu](https://github.com/m4dm4x1337/initramfs-admin-grub-menu)
  adds convenient GRUB entries for initramfs administration and recovery.

## Contributing

Contributions are welcome. Changes to partitioning, encryption, or resizing
logic should include tests with representative images and an actual boot
test. Feel free to fork this repository and submit pull requests.

## License

This project is licensed under the GNU General Public License version 3 or
later. See [`debian/copyright`](initramfs-expand-to-max-size/debian/copyright)
for details.

## Author

`initramfs-expand-to-max-size` is developed and maintained by m4dm4x1337.

## Donations 🥺

 ❤️ Please donate ❤️

![QR code for donations](https://raw.githubusercontent.com/m4dm4x1337/tor-router-gnome/master/tor-router-gnome/usr/share/pixmaps/tor-router-gnome-donation.png)

This project is open source, and the only income comes from the donators. If you like the project, please donate, thank you!

[bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx](bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx)
