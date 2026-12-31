# Synthetic rehearsal · No block devices

These are invented planning values. The small rehearsal below uses regular files only, not the illustrated disks. Never use these names or numbers to authorize a write.

| Role | Fictional label | Bytes | Logical sector | Location |
|---|---|---:|---:|---|
| Original | DEMO-SRC | 256000000000 | 512 | Internal SATA, source chassis |
| Working copy | DEMO-DST | 768000000000 | 512 | USB bridge, then native NVMe |
| Log volume | DEMO-LOG | 32000000000 | 512 | Independent removable media |
| Live boot | DEMO-BOOT | 16000000000 | 512 | UEFI rescue stick |

Host `workstation.example` moves from `source.example` hardware to `receiver.example` hardware. The nominal destination excess is 512000000000 bytes before GPT, alignment and filesystem overhead. Do not resize before readback. If the destination reports 4096-byte logical sectors internally, **stop** even if capacity is unchanged. Example Bluetooth list: keyboard on host slot 2, travel mouse, headset. Re-pair all three; test typing, pointing, playback and microphone independently.

**RUN ON: any Linux workstation — unprivileged Bash; GNU ddrescue 1.30 and GNU coreutils.** Use an existing trusted scratch parent with space. The subshell prints the fresh directory so you can inspect or remove just that directory afterward.

```bash
(
  set -euo pipefail
  lab=$(mktemp -d "${TMPDIR:-/tmp}/migration-demo.XXXXXXXX")
  cd "$lab"
  echo "Scratch files: $lab"
  head -c 1048576 /dev/urandom > source.demo
  truncate -s 2097152 destination.demo
  n=$(stat -c %s source.demo)
  ddrescue -q -n -X 0 --mapfile-interval=10,30 source.demo destination.demo proof.map
  ddrescuelog -D proof.map
  cmp -n "$n" -- source.demo destination.demo
  echo "MATCH $n"
  printf X >> destination.demo
  cmp -n "$n" -- source.demo destination.demo
  if cmp -s source.demo destination.demo; then exit 1; else test "$?" = 1; fi
  echo 'Larger destination: prefix matches, whole files differ'
)
```

Expect `MATCH 1048576` and a line explaining the unequal whole files. This rehearses byte comparison, not bootability or safe disk selection. To test the coverage guard in [acquisition](../docs/01-acquisition.md), set `map` to the generated proof.map and `n` to 1048576. Run only the inline gawk command. Expect zero exit; repeat with 1048577 and require nonzero. A map can be marked finished but represent the wrong length.
