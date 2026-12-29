# ADIOS I/O Scheduler (A24)

> ⚠️ **Beta.** Use at your own risk and back up your data first.

Out-of-tree **ADIOS** (Adaptive Deadline I/O Scheduler) kernel module packaged for KernelSU / Magisk on the Samsung Galaxy A24 (MT6789).

## Why ADIOS

- **Latency-aware scheduling:** Learns a latency model from your storage and adapts request deadlines to it.
- **Responsiveness under heavy I/O:** Favors reads and synchronous requests, which may reduce UI stutter during installs or updates.
- **Self-tuning:** Adapts to actual device performance over time.
- **Temproot-friendly:** Needs no extra helper modules and makes no permanent system changes.

## Tested Firmware

- Kernel: `6.12.69-android16-6-abA245FXXSEGZK2-4k`
- Device: SM-A245F (Android 17 / One UI 9)
- Root: KernelSU temproot. **Magisk is untested.**

`customize.sh` checks `uname -r` and aborts on mismatched kernels to reduce the risk of crashes.

## Installation

1. Download the latest zip from [Releases](https://github.com/zxxyall/adios-a24-scheduler/releases/latest).
2. Flash it in KernelSU (or Magisk, untested).
3. Soft reboot.
4. If `adios` is not active, do a full reboot and re-enable temproot.

**Updating:** flash the new zip over the old one, do a full reboot, then re-enable temproot.

## Verify

```sh
su
for d in sda sdb sdc; do echo "$d: $(cat /sys/block/$d/queue/scheduler)"; done
```

`[adios]` in brackets means it is active.

## Notes

- Applies `adios` to `sda`, `sdb`, and `sdc` once loaded.
- Fixed module ID (`adios_a245f`), so updates don't create duplicates.
- Does not touch `persist.*` properties or `settings put`.
- `Permission denied` when reading write-only `reset_*` nodes is normal.
- Uninstalling restores `ssg` on `sda`, `sdb`, and `sdc`.

## Build Changes

The source is adapted to build out-of-tree against the stock A24 `module_versions` CRC tables and KCFI. Symbols not exported by the device kernel are replaced or stubbed, so behavior may differ slightly from upstream.

## Reporting Bugs

Open an issue with your `uname -r`, the steps to reproduce, and the output of `su -c dmesg` taken right after the problem. If the phone rebooted, attach any logs from `/sys/fs/pstore`.

## Credits & License

- Original scheduler by Masahito Suzuki: [firelzrd/adios](https://github.com/firelzrd/adios)
- Licensed under GPL-2.0, see `LICENSE`.
