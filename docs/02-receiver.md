# 2 · Adapt the verified copy to its new hardware

**RUN ON: powered-off receiver.** Disconnect AC, follow the service manual for internal battery isolation and ESD protection. Check connector, protocol, length, keying, sidedness, clearance and thermal pads. Store the original receiver disk separately. Fit only the clone if possible. Reconnect battery and AC; keep Ethernet unplugged. Select the rescue USB explicitly in the UEFI boot menu. Do not let the installed OS boot yet.

## Check the physical target

**RUN ON: receiver rescue, root Bash.** Re-enumerate; do not reuse any USB names. Select `DISK`, `ESP` and `ENC` from the new inventory. Verify both partitions have the selected parent. Compare full serial privately and native capacity and LBA size with the USB evidence. A bridge serial may differ: resolve any discrepancy before writes. Leave all secondary disks untouched.

```bash
cat /sys/class/dmi/id/product_name
test -d /sys/firmware/efi && echo UEFI
lsblk -be7 -o NAME,PKNAME,MODEL,SERIAL,SIZE,START,LOG-SEC,PHY-SEC,FSTYPE,MOUNTPOINTS
lspci -Dnnk; efibootmgr -v
readlink -f "/sys/class/block/$(basename "$(realpath -e "${DISK:?}")")"
smartctl -H -A "$DISK"
sgdisk -v "$DISK"
cryptsetup isLuks --type luks2 "${ENC:?}"
```

A secondary GPT at the old final LBA is expected on a larger disk. Read diagnostic text even on exit zero. Stop for CRC errors, overlaps, changed starts, ambiguous geometry or unrelated warnings. Defer growth. Compare the firmware path with the new ESP PARTUUID. Preserve VMD settings. If Secure Boot is enabled, use your verified signing chain; do not improvise a signing key, replace a boot manager with a UKI or disable security to bypass an error.

## Back up, unlock and inspect

**RUN ON: receiver rescue.** Set `BACKUP` to a new private directory on a verified independent encrypted backup mount, not the ESP, clone or live RAM. Confirm its backing device with `findmnt -T` and check space. An approved offline original must remain available. Use the mapper name from the installed boot configuration. The rest of this example applies only to `root`, `@` and `/boot`.

```bash
umask 077
findmnt -T "${BACKUP:?}"; df -h "$BACKUP"
sgdisk --backup="$BACKUP/gpt.bin" "$DISK"
test ! -e /dev/mapper/root && cryptsetup open --type luks2 "$ENC" root
cryptsetup status root
```

Enter the passphrase locally. Stop unless the mapper points to the exact clone partition. Never open the source copy. Check each command before proceeding.

**RUN ON: receiver rescue, confirmed clone.**

```bash
M=$(mktemp -d /mnt/clone.XXXXXXXX)
mount -t btrfs -o ro,rescue=nologreplay,subvol=@ /dev/mapper/root "$M"
findmnt -M "$M"; btrfs device stats -c "$M"; btrfs subvolume list "$M"
cat "$M/etc/hostname" "$M/etc/fstab"
blkid "${ESP:?}" "$ENC"
```

Check the installed root, subvolumes and ESP UUID. Stop if this is not the expected system. Check for a standalone `/usr`, separate kernels or other required mounts. Do not proceed with a missing or symlinked boot directory.

**RUN ON: receiver rescue, same shell.**

```bash
mount -t vfat -o ro,nosuid,nodev,noexec "$ESP" "$M/boot"
findmnt -R "$M"; df -h "$M/boot"
tar -C "$M/boot" -cf "$BACKUP/esp.tar" .
tar -C "$M/boot" -df "$BACKUP/esp.tar" .
tar -C "$M" -cf "$BACKUP/etc.tar" etc
tar -C "$M" -df "$BACKUP/etc.tar" etc
for k in "$M"/usr/lib/modules/*; do
  for driver in vmd nvme dm_crypt btrfs; do modinfo -b "$M" -k "${k##*/}" -F filename "$driver"; done
done
for uki in "$M"/boot/EFI/Linux/*.efi; do
  echo "$uki"; lsinitcpio "$uki" | grep -E 'vmd[.]ko|nvme|cryptsetup|encrypt|dm-crypt|btrfs'
done
```

Protect the configuration archive like a credential. Confirm free space, exit statuses, and actual Limine defaults, entry-tool drop-ins, menu, `etc/kernel/cmdline`, `etc/mkinitcpio.conf.d` and installed rebuild hooks. Compare root PARTUUID and mapper names. `(builtin)` does not require a module file. If boot images lack a required modular storage driver, add it explicitly; do not reinstall a bootloader just because the motherboard changed.

## Clone-only repairs

**RUN ON: receiver rescue, after backup and explicit approval.** Confirm external power, work outside the mount tree, and remount cleanly. Use the installed mount options; example below is for the specified layout only. Stop at any error and never write into an unmounted `/boot` directory.

```bash
cd /
umount "$M/boot" && umount "$M"
mount -t btrfs -o subvol=@,noatime,compress=zstd:1 /dev/mapper/root "$M"
mount -t vfat -o umask=0077 "$ESP" "$M/boot"
findmnt -R "$M" -o SOURCE,TARGET,OPTIONS
```

- Verify mapper and ESP again. On Intel VMD with both drivers available, put `MODULES+=(vmd nvme)` in a **new** late file such as `etc/mkinitcpio.conf.d/95-migration-vmd.conf` under the mounted clone. Leave existing arrays and encryption hooks intact. Other hardware may not need this change.
- Move any active stale resume drop-in outside the include directory, retaining a backup. Check all sources of `resume=` and `resume_offset=`. Disable hibernation, hybrid sleep and suspend-then-hibernate using a new `[Sleep]` drop-in until swap capacity and offsets are revalidated. Never boot a hibernated source image.
- Record and temporarily mask the installed network managers, VPN, independent radios and sync services needed for isolation. For a systemd unit use `systemctl --root="$M" mask NetworkManager.service tailscaled.service` only if appropriate; check the links under the clone, not the live system. Preserve existing masks. Unplug cables and disable the radio in hardware if possible. Live `rfkill` alone does not persist. For modular Intel wireless, where the boot chain honors external arguments, a temporary `module_blacklist=iwlwifi,iwlmvm systemd.mask=iwd.service systemd.mask=wpa_supplicant.service` can be appended to the **current** menu command lines after generation. Back up that menu and verify the exact delta. Do not boot old snapshot entries.
- If supported, temporarily set `FIND_BOOTLOADERS=no` in a late Limine entry-tool drop-in to avoid scanning unrelated drives. Remove only that override after generation.

**RUN ON: receiver rescue.** Confirm `arch-chroot -r` preserves resolver settings on this build. Replace the example kernel package with each installed one. Preview the command line before starting the rebuild. Check the build log for skipped images even when the tool exits zero.

```bash
arch-chroot -r "$M" /usr/bin/limine-entry-tool --get-cmdline linux-omarchy --no-hooks
arch-chroot -r "$M" /usr/bin/limine-mkinitcpio >"$BACKUP/build.log" 2>&1
```

**RUN ON: receiver rescue, for each active UKI.** Set `UKI` to its verified mounted file. Use separate output files so objcopy never rewrites the original. Compare the complete BLAKE2b digest to the exact menu path when enabled. A menu hash is not a Secure Boot signature.

```bash
T=$(mktemp -d /run/inspect.XXXXXXXX)
lsinitcpio "${UKI:?}" | grep -E 'vmd[.]ko|nvme|cryptsetup|encrypt|dm-crypt|btrfs'
objcopy --dump-section .cmdline="$T/args" "$UKI" "$T/pe"
tr -d '\000' < "$T/args"; echo
b2sum "$UKI"
```

Require the correct root references, drivers, keyboard and unlock support, no stale resume args, current menu paths, sufficient ESP space and a working firmware entry pointing to Limine. Only compare the fallback binary to Limine if that is the intended layout. If no viable entry exists, stop for a firmware-specific repair. Sync, unmount all children in reverse order then root, close only the verified mapping, unmount backup media and power off. Remove rescue media. [First boot](03-commissioning.md).
