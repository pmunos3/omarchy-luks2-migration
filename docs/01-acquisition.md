# 1 · Cold acquisition on the source chassis

## Before outage

- Confirm independent backups of irreplaceable data. A rollback disk is not a current backup after cutover. If the source is deteriorating, do not run stress tests, automatic retries or a second read pass. Stop here and use a recovery specialist where needed.
- Save work, finish pending uploads and inventory local caches, external mounts, application databases and virtual machines. A cloud mount is not a local replica. Record credentials recovery procedures without recording credentials. Confirm local password access, a working wired keyboard and the **Bluetooth re-pair list**.
- Check recipient fit, cooling and single/double-sided clearance. Verify new disk capacity in **bytes**, not marketing size. Use equal logical sector size through the bridge and internally. A larger disk can retain stale data beyond the copied region: require a trusted empty or separately sanitized target.
- Download SystemRescue from the publisher, check the published checksum and signature where available. With separate permission to erase the installer stick, create it per publisher instructions. Reconnect, compare the image-length prefix and rehearse UEFI boot on the receiver. Record which disks the rescue kernel sees. Shut that machine down before moving the stick. This rehearsal is not the acquisition.

**RUN ON: installed source, before shutdown.** Identify the real backing partition and mapper; `root` below is an example. Set `ENC` to the verified LUKS partition path in the local shell. Use a masked local prompt, never an inline passphrase.

```bash
hostname; cat /sys/class/dmi/id/product_name
findmnt /; findmnt /boot; lsblk -f
sudo cryptsetup status root
sudo cryptsetup open --type luks2 --test-passphrase --disable-external-tokens --tries 1 "${ENC:?set confirmed encrypted partition}"
```

Require success. Record disk identities privately, including full serials, transport, capacities, logical sectors and physical port. Record root subvolume, mapper, `fstab`, kernel releases and boot arguments. Shut down cleanly, not hibernate.

## Live environment

**RUN ON: source chassis — UEFI rescue, root shell.** Keep original internal, new SSD in the USB enclosure and an independent writable log device attached. Disconnect unrelated drives when powered off. Keep AC connected and prevent lid sleep. Never select by disk letter, size or serial suffix alone.

```bash
cat /sys/class/dmi/id/product_name
test -d /sys/firmware/efi && echo UEFI
lsblk -be7 -o NAME,TYPE,MODEL,SERIAL,SIZE,LOG-SEC,PHY-SEC,TRAN,RO,FSTYPE,MOUNTPOINTS
lsusb -t; swapon --show; findmnt
command -v ddrescue ddrescuelog gawk cmp blockdev smartctl
```

Reconcile full identities with the recorded baseline. Set `SRC` and `DST` to unique **whole-disk** by-id paths, `LOGPART` to a filesystem **partition** on a third disk. Resolve symlinks with `readlink -f`. Inspect parents and children, holders in sysfs, open users, inactive swap, signatures (`wipefs --no-act`) and SMART (`smartctl -H`, bridge-specific mode if required). Stop for any unexplained signature on a fresh destination, in-use device, ambiguous bridge, or changed device. No open LUKS mapping on either SSD. Never mark the live USB as a destination.

**RUN ON: same source rescue shell.** Run checks individually. Abort on failure. Mount only the verified log partition, inspect existing logs first and prove persistence before acquisition.

```bash
lsblk -o NAME,TYPE,SIZE,RO,MODEL,TRAN,MOUNTPOINTS "${SRC:?}" "${DST:?}"
lsblk -s -o NAME,TYPE,SIZE,MODEL,TRAN "${LOGPART:?}"
blockdev --getsize64 "$SRC"; blockdev --getsize64 "$DST"
blockdev --getss "$SRC"; blockdev --getss "$DST"
blockdev --setro "$SRC"
blockdev --getro "$SRC"
lsblk -o NAME,RO,MOUNTPOINTS "$SRC" "$DST"
mkdir -p /mnt/migration
mount -o ro,nodev,nosuid,noexec "$LOGPART" /mnt/migration
findmnt -M /mnt/migration -o SOURCE,FSTYPE,OPTIONS
ls -la /mnt/migration
```

Require RO=1 for source and every source partition; target RO=0. Confirm the log mount resolves to the exact partition. If any previous map or worker exists, use the interruption procedure, not a new job. After log-write approval, remount only this volume writable. Use `mktemp` for a marker there, sync it, unmount normally, mount the same partition writable again with nodev,nosuid,noexec and verify marker contents. Check free space. Make a fresh run directory on that mount and assign its absolute path to `RUN`. Protect the logs physically. Never use live `/root` or RAM as the only map storage.

## Irreversible boundary

**The next operation overwrites the entire source-length region of the destination.** Require signed approval of the exact destination, no automount, one writer, no reconnect since inspection and no stale map. Run in a local console or a supervised transient service that survives SSH loss. Use a separate observer. Do not run this inside an ordinary disconnect-prone SSH shell.

**RUN ON: source rescue only, after manual checks.** This additional gate is not a substitute for the identity checks. Set `EXPECTED_BYTES`, `EXPECTED_TARGET_BYTES`, `EXPECTED_SOURCE_SERIAL` and `EXPECTED_LOG_SERIAL` from the independent private baseline (log serial means parent disk). Require all serials nonempty and unique. Disable all swap in the rescue environment before this gate; if any is in use, stop and investigate. The single-use directory prevents accidental replay.

```bash
(
  set -euo pipefail
  src=$(realpath -e "${SRC:?}"); dst=$(realpath -e "${DST:?}")
  log=$(realpath -e "${LOGPART:?}"); run=$(realpath -e "${RUN:?}")
  [[ $src != "$dst" && -b $src && -b $dst && -b $log && -d $run ]]
  [[ $(lsblk -dnro TYPE "$log") == part ]]
  parent=$(lsblk -dnpo PKNAME "$log")
  [[ -b $parent && $parent != "$src" && $parent != "$dst" ]]
  [[ $(findmnt -nro MAJ:MIN -T "$run") == "$(lsblk -dnro MAJ:MIN "$log")" ]]
  [[ $(lsblk -dnro TYPE "$parent") == disk ]]
  [[ $(lsblk -dnro SERIAL "$src") != "$(lsblk -dnro SERIAL "$dst")" ]]
  [[ $(lsblk -dnro SERIAL "$parent") != "$(lsblk -dnro SERIAL "$dst")" ]]
  [[ $(lsblk -dnro SERIAL "$parent") != "$(lsblk -dnro SERIAL "$src")" ]]
  for disk in "$src" "$dst"; do
    [[ $(lsblk -dnro TYPE "$disk") == disk ]]
    mounts=$(lsblk -nro MOUNTPOINTS "$disk" | tr -d '[:space:]'); [[ -z $mounts ]]
    nodes=$(lsblk -nrpo NAME "$disk"); [[ -n $nodes ]]
    while read -r node; do
      [[ $(lsblk -dnro TYPE "$node") =~ ^(disk|part)$ ]]
      holders=$(ls -A "/sys/class/block/${node##*/}/holders"); [[ -z $holders ]]
      if [[ $disk == "$src" ]]; then [[ $(blockdev --getro "$node") == 1 ]]; fi
    done <<< "$nodes"
  done
  [[ $(blockdev --getro "$src") == 1 && $(blockdev --getro "$dst") == 0 ]]
  n=$(blockdev --getsize64 "$src"); [[ $n == "${EXPECTED_BYTES:?}" && $n -gt 0 ]]
  [[ $(blockdev --getsize64 "$dst") -ge $n ]]
  [[ $(blockdev --getss "$src") == "$(blockdev --getss "$dst")" ]]
  sig=$(wipefs --no-act --noheadings --output TYPE "$dst"); [[ -z $sig ]]
  swaps=$(swapon --show=NAME --noheadings); [[ -z $swaps ]]
  [[ $(lsblk -dnro SERIAL "$src") == "${EXPECTED_SOURCE_SERIAL:?}" ]]
  [[ $(lsblk -dnro SERIAL "$parent") == "${EXPECTED_LOG_SERIAL:?}" ]]
  [[ $(blockdev --getsize64 "$dst") == "${EXPECTED_TARGET_BYTES:?}" ]]
  serial=$(lsblk -dnro SERIAL "$dst"); [[ -n $serial ]]
  read -r -p 'Enter approved full destination serial from private worksheet: ' confirm
  [[ $confirm == "$serial" ]]
  mkdir "$run/acquisition"
  cd "$run/acquisition"
  ddrescue -f -n -X 0 --mapfile-interval=10,30 "$src" "$dst" copy.map >progress.log 2>&1 || { rc=$?; echo "STOP: writer exit $rc"; exit "$rc"; }
  sync -f copy.map
  echo 'Writer exited successfully. Verification still required.'
)
```

Confirm these options with the installed GNU ddrescue; this conservative healthy-disk profile stops on the first read error. If interrupted, preserve the map and logs, confirm no writer remains, re-identify all media and review source health. Never restart automatically. For an approved resume on the same unchanged pair, use the original map and input-size check (`-I`), not fresh-start signature checks, a new map or a reversed pair. A timeout is not evidence a job stopped.

## Proof before any repair

**RUN ON: source rescue after writer success.** Recheck identities, inactivity, source protection and log mount. On stable media only, run the following in the same shell. The inline GNU awk example expects a standard GNU ddrescue 1.30 hex map and a decimal byte count below 2^53. Stop and inspect any different format. The map must cover the *original* byte count without gaps. Do not compare entire unequal disks.

```bash
(
  set -euo pipefail
  n=$(blockdev --getsize64 "${SRC:?}"); [[ $n == "${EXPECTED_BYTES:?}" && $n -gt 0 ]]
  map="${RUN:?}/acquisition/copy.map"
  blockdev --flushbufs "${DST:?}"
  ddrescuelog -t "$map"; ddrescuelog -D "$map"
  gawk -v expected="$n" '
    /^[[:space:]]*(#|$)/ {next}
    !status {status=1; if (NF!=3 || $2!="+" || $1 !~ /^0x[0-9A-Fa-f]+$/ || $3 !~ /^[0-9]+$/) bad=1; next}
    { if (NF!=3 || $3!="+" || $1 !~ /^0x[0-9A-Fa-f]+$/ || $2 !~ /^0x[0-9A-Fa-f]+$/ || strtonum($1)!=pos || strtonum($2)<=0) bad=1
      pos+=strtonum($2) }
    END {exit (bad || !status || expected !~ /^[1-9][0-9]*$/ || expected>=9007199254740992 || pos!=expected)}
  ' "$map"
  cmp -n "$n" -- "$SRC" "$DST"
  echo "MATCH $n"
)
```

Only accept exit zero and `MATCH` with the correct length. `cmp` exit 1 means different; a higher code means a comparison error. Preserve proof, sync, leave the log directory, unmount the log volume and power down. Wait for physical power-off. **Do not unlock both copies or boot the original online.** [Continue on the receiver](02-receiver.md).
