# 0 · Make a 16 GB SystemRescue USB

**Purpose:** boot a temporary Linux environment without starting the installed OS. Prepare this before the outage, on a healthy Linux workstation with Bash, GNU coreutils, util-linux, GnuPG, curl and sudo. Read the [scope and stop conditions](../README.md#applicability) first. If the only working copy is unlocked and you cannot unlock it again, do not shut it down.

> **Erases the selected flash drive.** Back it up first. Use one dedicated 16 GB stick. Disconnect other removable storage, especially the destination SSD and the separate drive for the recovery map and logs. Do not use the only copy of your fallback installer. The guide ZIP is not a boot image.

## Download and verify

Open the [official downloads page](https://www.system-rescue.org/Download/) and select the **amd64** ISO, its SHA256 checksum and detached signature, plus the public signing key.[1] The following is a pinned 13.04 example, not a claim about the latest release. For a different version, use the matching links and filenames throughout. Work in a fresh empty directory on the workstation, never on the flash drive. Keep this Bash session open. Stop on any error.

**RUN ON: preparation workstation — normal Linux session**

```bash
iso=systemrescue-13.04-amd64.iso
key=gnupg-pubkey-fdupoux-20210704-v001.pem
curl -qfsSL --proto "=https" --proto-redir "=https" -O https://fastly-cdn.system-rescue.org/releases/13.04/systemrescue-13.04-amd64.iso
curl -qfsSL --proto "=https" --proto-redir "=https" -O https://www.system-rescue.org/releases/13.04/systemrescue-13.04-amd64.iso.sha256
curl -qfsSL --proto "=https" --proto-redir "=https" -O https://www.system-rescue.org/releases/13.04/systemrescue-13.04-amd64.iso.asc
curl -qfsSL --proto "=https" --proto-redir "=https" -O https://www.system-rescue.org/security/signing-keys/gnupg-pubkey-fdupoux-20210704-v001.pem
sha256sum --check --strict "$iso.sha256"
stat -c '%n: %s bytes' "$iso"
ring=$(mktemp -d) && gpg --homedir "$ring" --show-keys --fingerprint "$key"
```

Require exactly one `OK` for the expected ISO. Check the full primary fingerprint against an independently trusted project key record before importing. A checksum detects corruption, not a compromised mirror; fetching a key and signature together does not independently authenticate the signer. If trust is unresolved, stop.

**RUN ON: preparation workstation — same session**

```bash
gpg --homedir "$ring" --import "$key" &&
  gpg --homedir "$ring" --verify "$iso.asc" "$iso"
```

Require a good signature from the expected key. Record the release, digest, byte count and signature result in the [private worksheet](../templates/record.md). Do not proceed on a bad, missing or unexpected signature.

## Identify the stick before writing

**RUN ON: preparation workstation — run once without the stick and again after insertion**

```bash
hostname
lsblk -bpo NAME,TYPE,TRAN,RM,RO,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
ls -l /dev/disk/by-id/usb-*
swapon --show
```

An empty USB listing before insertion is normal. Identify the single new **whole disk** by physical port, USB transport, model, full unique serial and actual capacity in bytes. A nominal 16 GB device may display less. It must exceed the ISO size. Never select by capacity or `/dev/sdX` alone. Stop if ambiguous. Do not publish the identifiers.

Close file managers and unmount each mounted partition on that stick using the desktop’s Unmount action (not Power Off). Repeat the checks. Stop for any mount, swap, active mapping, open user, read-only device or unexpected disk. Never force unmount. Do not format the stick or copy the ISO as a file.

**RUN ON: preparation workstation — enter the complete `/dev/disk/by-id/usb-…` whole-disk path, never a `-partN` link**

```bash
read -r -p 'Verified USB by-id path: ' usb
check_stick() (
  set -euo pipefail
  [[ $usb == /dev/disk/by-id/usb-* && -L $usb && -b $usb ]] || exit 1
  [[ $(lsblk -dnro TYPE "$usb") == disk ]] || exit 1
  [[ $(lsblk -dnro TRAN "$usb") == usb ]] || exit 1
  [[ $(lsblk -dnro RO "$usb") == 0 ]] || exit 1
  size=$(lsblk -bdnro SIZE "$usb") || exit 1
  bytes=$(stat -c %s -- "$iso") || exit 1
  (( bytes > 0 && size > bytes )) || exit 1
  mounts=$(lsblk -nrpo MOUNTPOINTS "$usb") || exit 1
  [[ -z ${mounts//[[:space:]]/} ]] || exit 1
  types=$(lsblk -nrpo TYPE "$usb") || exit 1
  while read -r t; do [[ $t == disk || $t == part ]] || exit 1; done <<< "$types"
  lsblk -bpo NAME,TYPE,TRAN,SIZE,MODEL,SERIAL,MOUNTPOINTS "$usb"
)
check_stick && echo 'Review identity again before authorizing erase'
```

## Write once, then read back

**Stop for separate owner approval to erase this exact stick.** Check the printed identity against your record. The checks cannot distinguish a spare USB stick from a valuable USB SSD. Do not change connected devices. This uses the publisher’s Linux raw-write method; the resulting rescue filesystem is read-only.[2] Keep persistent logs elsewhere.

**RUN ON: preparation workstation — destructive, only after approval**

```bash
(
  set -euo pipefail
  check_stick || exit 1
  sha256sum --check --strict "$iso.sha256"
  gpg --homedir "$ring" --verify "$iso.asc" "$iso"
  read -r -p "Type ERASE $usb to proceed: " reply
  [[ $reply == "ERASE $usb" ]] || exit 1
  check_stick || exit 1
  sudo dd if="$iso" of="$usb" bs=4M conv=fsync,nocreat status=progress
  sync
  echo 'Write finished; readback still required'
)
```

Wait for a successful exit. On timeout or disconnect, check whether the writer is still running. Do not unplug or automatically repeat a write. After success, safely eject, physically reconnect, repeat the inventory and unmount any automounts. Match the original serial and capacity again, even if the kernel name changed. If the by-id link changed, stop and resolve the discrepancy. **Do not repeat the write.**

**RUN ON: preparation workstation — read-only verification after reconnect**

```bash
check_stick &&
  bytes=$(stat -c %s -- "$iso") &&
  sudo cmp -n "$bytes" -- "$iso" "$usb" &&
  echo 'PASS: every ISO byte matches the reconnected USB'
```

Require the PASS line. The stick is larger than the ISO; comparing whole-device hashes would include unrelated trailing bytes. A mismatch, short read or I/O error disqualifies the stick. Safely eject after verification.

## Rehearse UEFI boot before the outage

Shut down the receiver normally. Insert only the rescue USB as external storage. Use the manufacturer’s one-time boot menu, select the UEFI USB entry and start the default live environment. If firmware rejects the image, stop and review the signing and Secure Boot policy rather than changing firmware settings blindly.

**RUN ON: receiver — SystemRescue live console, not the installed OS**

```bash
test -d /sys/firmware/efi && echo UEFI
lsblk -o NAME,TYPE,SIZE,MODEL,FSTYPE,MOUNTPOINTS
for t in ddrescue ddrescuelog cryptsetup btrfs sgdisk efibootmgr arch-chroot nvme smartctl; do
  command -v "$t" || echo "MISSING: $t"
done
```

Require `UEFI`, the expected internal disk and all tools needed for your hardware. Confirm the internal filesystems are unmounted. Do not unlock, repair or image anything during rehearsal. Record the result, shut down fully, then move the USB to the **source chassis** for [cold acquisition](01-acquisition.md). Re-identify all devices there. Passing readback alone does not prove bootability.

## Sources

[1] https://www.system-rescue.org/Download

[2] https://www.system-rescue.org/Installing-SystemRescue-on-a-USB-memory-stick
