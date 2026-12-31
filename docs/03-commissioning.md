# 3 · Commission the replacement

## Offline first boot

Keep the original powered off and the replacement disconnected. Select a current rebuilt Limine entry. Enter LUKS and login credentials locally. If unlock or boot fails, record the last message and return to receiver rescue, not to acquisition.

**RUN ON: installed replacement, local console.**

```bash
hostname; uname -r; findmnt /; findmnt /boot
lsblk -be7 -o NAME,MODEL,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo cryptsetup status root
ip -br a; ip route; ip -6 route; rfkill list
systemctl --failed; systemctl --user --failed
systemctl is-active NetworkManager tailscaled sshd
systemctl is-enabled NetworkManager tailscaled sshd
sudo ss -lntup; sudo ufw status verbose
lspci -nnk; lsusb
```

An inactive or masked unit may intentionally return nonzero. Confirm actual inactivity and local access, not just configuration. Check service journals and all mounts, including home, logs and caches. Verify the desktop is running from the new disk. Keep a console available while changing access.

## Restore one path at a time

1. Verify the original is offline. Stop cloud clients, check pending edits and close applications using their mounts. Record the exact service name and mount path; `systemctl --user mask --runtime --now "$UNIT"` is temporary. Check process absence and `findmnt -M "$MOUNTPOINT"`. A failed state is not proof of clean unmount. Preserve local caches before restarting. Recheck runtime masks after logout or restart.
2. Review SSH password policy, inherited sudo grants, PAM, listeners and firewall. A global rate limit is not an allowlist. Do not disable the firewall or lock out the owner. Allow only approved management paths. Keep the installed SSH pin distinct from every ephemeral rescue key. Compare the host key locally before trusting it; never turn off strict checking.
3. With the cable still out, remove only the migration-created network manager mask. Keep Wi-Fi disabled, prevent Ethernet profile autoconnect, and configure a temporary LAN-only profile. For NetworkManager the relevant settings are `connection.autoconnect no`, `ipv4.method auto`, `ipv4.never-default yes`, `ipv4.ignore-auto-routes yes`, `ipv4.ignore-auto-dns yes` and `ipv6.method disabled`. A local subnet still exposes local services. Connect the cable, activate only that profile, verify no unwanted route and test a second SSH session.
4. Restore DHCP gateway and DNS after review. Test HTTPS and persistent login. Bring up the existing VPN service only once; check its console and device identity before attempting any new enrollment. Never start two systems with copied machine, VPN or sync identities. Check routing in both directions: `ip route get "$PEER" from "$LAN_ADDRESS"` and `ip rule`. If an accepted subnet overlaps Ethernet, test a narrowly scoped local-source and local-destination policy before persisting it to the specific trusted profile. Do not copy a priority, address or subnet from an example.
5. Remove only the recorded temporary radio arguments, check both current boot entries, and recheck after reboot. Match saved profiles to the new interface and approved network. Verify connection, actual routing and failover separately. Reconcile sync caches and remote state before unmasking individual clients. An active mount does not prove successful reconciliation.
6. Check drivers against installed kernel versions. Use distribution-supported packages and the installed Limine hook. On hybrid graphics preserve integrated graphics and a bootable fallback. Do not unload the running desktop driver. Validate both images again before reboot. A shared-library version mismatch calls for a compatible package or rebuild, never an invented SONAME link. Test the fingerprint daemon separately from enrollment or a real match. Keep password-based recovery available.

## Optional growth: four checks, in order

Skip if capacity already matches. **Do not apply to LVM, RAID, multi-device filesystems, partitions followed by another partition, or a nonstandard LUKS layout.** Never shrink. Preserve an offline original plus current backups. Require separate growth authorization.

1. **GPT:** Prefer receiver rescue for partition edits. Keep all clone partitions inactive and mapper closed. Back up GPT and the LUKS header to protected independent storage. Compare the original starts, types, GUIDs and sector sizes. Inspect `sgdisk -v`; if the *only* issue is secondary GPT placement after copying to a larger disk, relocate it with the documented `sgdisk -e` operation on the confirmed clone and recheck. Stop on any other failure. Never format or initialize a new table.
2. **Last partition:** Use a GPT-aware tool to extend the **end only** of the verified final partition into contiguous free space. Choose an aligned end below the backup GPT. Rehearse on a disposable replica; preview and verify the exact change. Do not delete and recreate partitions. Confirm unchanged partition starts, types, disk GUID, PARTUUIDs, ESP and LUKS identity. Reboot before relying on changed geometry. Do not replay this step after it succeeds.
3. **LUKS2:** Unlock normally. Verify backing partition, mapped length and payload offset. For an ordinary single-segment full-length mapping the payload size is partition bytes minus offset bytes. If the mapping still has the old length, stop. Check for an explicit size, integrity layers or detached headers; use owner-authorized cryptsetup resizing only after diagnosis. Never transmit a passphrase or force a resize.
4. **Btrfs:** Check root identity again. A larger mapping and positive device slack establish room to grow. Unallocated space inside Btrfs is not the same as slack. Require one healthy device, no missing devices, no active balance, expected old size, and the correct read/write root.

**RUN ON: installed receiver, before filesystem growth.**

```bash
findmnt /; findmnt /boot
sudo cryptsetup status root
sudo blockdev --getsize64 /dev/mapper/root
sudo btrfs filesystem show --raw /
sudo btrfs filesystem usage -b /
sudo btrfs device stats -c /
sudo btrfs balance status /
```

**RUN ON: installed receiver, only after approval and all checks above.** Example applies exclusively to device ID 1 on the verified root mapper.

```bash
sudo btrfs filesystem resize 1:max / && sudo btrfs filesystem sync /
sudo btrfs filesystem usage -b /
sudo btrfs device stats -c /
df -B1 /
```

Require expected final device size, zero or explained alignment slack, and no new errors. Never restore the smaller pre-growth GPT over a grown filesystem. Leave hibernation off until the new memory requirement, swap allocation, physical offset and actual resume are verified. [Finish with acceptance and rollback](04-acceptance.md).
