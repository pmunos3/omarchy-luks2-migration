# 4 · Bluetooth, acceptance and rollback

## Re-pair all previously paired Bluetooth devices

A built-in adapter usually changes with the chassis. BlueZ stores bonding state by local controller and peer. Copying the encrypted system preserves the old files, not necessarily a usable bond with the new controller. **Plan to re-pair every prior Bluetooth device.** A transferred USB Bluetooth controller may retain a working bond; test it before removing anything. A proprietary USB receiver is not automatically Bluetooth.

1. Keep a wired keyboard, touchpad or mouse available. Keep the old host off. Select the new controller, check power and unblock only the intended radio. Do not delete the BlueZ database or copy pairing secrets.
2. In Omarchy Bluetooth settings, put one accessory at a time in pairing mode. Select the intended host slot on multi-host devices. Remove only a stale entry for that accessory if necessary. If the accessory remembers the former computer, forget the old pairing on it as appropriate. Compare prompts on both ends and accept only a match.
3. Connect, trust only your own device, and test its function. Repeat for keyboards, mice, headsets, speakers, controllers and other accessories. Test audio input and output separately. Confirm reconnect after a power cycle and again after login or reboot. Do not rely on a Bluetooth keyboard at the pre-boot LUKS prompt.

**RUN ON: installed receiver as the desktop owner.** Optional BlueZ diagnostics; keep device addresses out of shared records.

```bash
systemctl is-active bluetooth
rfkill list bluetooth
bluetoothctl list
bluetoothctl show
bluetoothctl devices Paired
bluetoothctl devices Connected
```

## Sign-off checklist

| Check | Evidence required |
|---|---|
| Boot | Two boots, owner unlock, password login, current kernel and desktop; note any fallback not tested |
| Storage | Correct root and ESP parents, geometry, intended capacity, device counters and backup location |
| Network | Expected routes, DNS, HTTPS, fresh SSH, one VPN identity, firewall and rollback access |
| Bluetooth | Re-pair all previous accessories; record functional and reconnect test per device |
| Applications | Open representative files, verify mounts and cloud edits on both ends; check failed units and crash logs |
| Graphics | Bound driver, display outputs and actual encoding or workload test, not just PCI detection |
| Security | Review inherited passwordless privileges, biometric fallback, temporary keys and rescue rules |
| Continuity | New backup and restore test, owner sign-off and original retention date |

## Stop and recover

- **Read error or incomplete map:** retain logs and original untouched. Do not boot the copy, automatically retry or repair the original. Escalate if media is unstable.
- **No disk or no unlock prompt:** boot rescue on the receiver, check native sector size, controller path, VMD support, boot arguments and ESP. Do not change firmware storage mode as a shortcut.
- **Black screen:** select a verified current alternative kernel or return to rescue. Do not assume older snapshots contain the new drivers. Restore only a matching menu and image set.
- **Network conflict:** physically isolate the replacement first. Verify which host owns each identity. Restore the original offline; do not allow either copy to sync until divergent files are reconciled.
- **Rollback after new work:** preserve new files separately, power down the replacement, and restore the chosen original physically. Never attach duplicate identities together. Never apply old partition or header metadata to a changed layout without a recovery plan.
- **Retirement:** archive the old machine offline. Use a different disk and fresh host credentials for reuse. Remove only verified obsolete VPN records. A passing boot is not consent to erase the rollback copy.
