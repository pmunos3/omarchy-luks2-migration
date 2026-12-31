<p align="center">
  <a href="https://www.omega23gamma.net/"><img src="assets/omega23gamma.png" width="104" height="104" alt="Omega23Gamma website"></a><br>
  <strong>Omega23Gamma</strong> · <a href="https://www.omega23gamma.net/">Website</a> · <a href="https://www.twitch.tv/omega23gamma">Twitch</a>
</p>

# Move an encrypted Omarchy installation to new hardware

**v2.0.2 · Operator field guide · UEFI / GPT / LUKS2 / Btrfs / Limine**

Keep the installation, replace the chassis. Clone the **whole locked disk** locally on the source computer. Verify every source byte before changing the clone. Move only the verified destination SSD to the receiver, then adapt its boot images in rescue mode. The original stays offline as rollback.

```text
SOURCE CHASSIS                                RECEIVER CHASSIS
internal SATA ──USB enclosure──► new NVMe ──► install internally
      │                          verify       rescue → repair → offline boot
      └─ original stays offline              old receiver SSD stored separately
External data volume: map + logs only        Never boot two copies online
```

> **Bluetooth:** keep wired input available. Inventory paired devices before shutdown. Re-pair **every previously paired Bluetooth device** on the replacement controller and test reconnect after reboot. A disk clone is not a controller migration.

## Read in order

0. [Download SystemRescue and image a 16 GB USB](docs/00-systemrescue.md) — verify the ISO, read back the stick and test UEFI boot.
1. [Scope, inventory and cold copy](docs/01-acquisition.md) — stop before the first write until identities are signed off.
2. [Receiver rescue and boot repair](docs/02-receiver.md) — verify the native disk and the installed boot chain.
3. [First boot, network and storage growth](docs/03-commissioning.md) — one identity online, one change at a time.
4. [Bluetooth, acceptance and rollback](docs/04-acceptance.md) — record evidence, not just a successful desktop login.
5. [Synthetic rehearsal](demo/worksheet.md) · [Blank operator record](templates/record.md) · [References](docs/references.md) · [Release notes](CHANGELOG.md).

**Not an unattended clone script.** This procedure was derived from a completed hardware migration. Hardware examples and rehearsal fixtures in this release are synthetic. They are not measurements, credentials or valid device selections. Command fragments assume Bash and require local verification. Only the harmless rehearsal uses test data. There is no reason to rerun imaging after a successful migration.

### Applicability

Use this path for a stable x86-64 UEFI machine, single GPT disk, FAT ESP at `/boot`, a standard inline LUKS2 container on the final partition, one Btrfs device with root `@`, and Limine-managed unified kernel images (UKIs). Adapt to the **installed** configuration. Stop for RAID, LVM, detached headers, multi-device Btrfs, TPM-only access, mismatched sector formats, missing signing material, unreadable media or a different boot chain. This is hardware replacement, not creation of two concurrent hosts.

### Distribution boundary

When sharing this guide, start from the reviewed public release. Keep real logs, disk images, completed worksheets and private working history out of shared copies. Never share passphrases, header backups, Bluetooth keys, SSH host keys or VPN state. See [security and recovery boundaries](SECURITY.md).

## Licensing and attribution

Copyright © 2026 pmunos3.

- **Documentation — [CC BY 4.0](LICENSE).** This includes the guide, diagrams, templates, synthetic examples and commands embedded in the Markdown. You may share and adapt them, including commercially. Give appropriate credit, link to the license, indicate changes and retain applicable notices. Do not imply endorsement. [Plain-language summary](https://creativecommons.org/licenses/by/4.0/).
- **Standalone utility scripts — [MIT](scripts/LICENSE).** Project scripts distributed under `scripts/` use MIT unless marked otherwise. Include the copyright and permission notice in copies or substantial portions. This release contains no standalone utility scripts.

These licenses apply to different parts of the project, not as alternatives for the same material. Referenced third-party software retains its own licenses.

The Omega23Gamma name and logo identify the publisher. The CC BY and MIT licenses do not grant rights to the logo or permission to imply endorsement. For adaptations, we recommend using your own header and crediting the source as shown below.

**Example credit** (adjust the changes statement to match your use):

> Adapted from [Omarchy LUKS2 Migration](https://github.com/pmunos3/omarchy-luks2-migration) by pmunos3, © 2026, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: shortened the checklist for a classroom lab.
