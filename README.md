# ADIOS I/O Scheduler (A24)

> ⚠️ **Beta.** Use at your own risk and back up your data first.

Out-of-tree **ADIOS** (Adaptive Deadline I/O Scheduler) kernel module packaged for **KernelSU (temproot)** on the Samsung Galaxy A24 (`MT6789`).

## Why ADIOS

- **Latency-aware scheduling:** Learns a latency model from your storage and adapts request deadlines to it.
- **Responsiveness under heavy I/O:** Favors reads and synchronous requests, which may reduce UI stutter during installs or updates.
- **Self-tuning:** Adapts to actual device performance over time.
- **Temproot-friendly:** Needs no extra helper modules and makes no permanent system changes.

## Firmware Compatibility

| Device | Firmware / Kernel | Status |
| --- | --- | --- |
| `SM-A245F` (Android 17 / One UI 9) | `6.12.69-android16-6-abA245FXXSEGZK2-4k` | **Verified** (KernelSU temproot) |
| Other A24 variants (`SM-A245M`, `SM-A245N`) or firmware builds | Other `uname -r` strings | **Untested** (aborts on mismatch) |

`customize.sh` checks `uname -r` and aborts on mismatched kernels to reduce the risk of crashes.

## Installation

1. Download the latest zip from [Releases](https://github.com/zxxyall/adios-a24-scheduler/releases/latest).
2. Flash it in **KernelSU Manager**.
3. Soft reboot.
4. If `adios` is not active, do a full reboot and re-enable temproot.

**Updating:** flash the new zip over the old one, do a full reboot, then re-enable temproot.

## Verify

```sh
su
for d in sda sdb sdc; do echo "$d: $(cat /sys/block/$d/queue/scheduler)"; done
```

`[adios]` in brackets means it is active.

## Runtime Check & Benchmarks

- **Runtime stability (verified on `SM-A245F`):** 10+ hours continuous use with `6,806,125` I/O requests dispatched on `sdc` (`held_wait: 0`, `aged: 0`, `wait_miss: 0`, `busy: 0 0 0`), zero errors in `dmesg`.
- **Measured `ssg` vs `ADIOS 4.0.0-rc1` (`fio`):** tested on `sdc` (UFS 2.2, `read_ahead_kb=128`, `nr_requests=62`), single shared `256M` file (`--direct=1 --ioengine=psync --bs=4k --numjobs=4 --time_based --runtime=15`), after a 10s warm-up per scheduler so ADIOS's cost model is settled:

| Workload | Metric | `ssg` (stock) | `adios 4.0.0-rc1` |
| --- | --- | :---: | :---: |
| **4K RandRead** | IOPS (BW) | **31.2k** (122 MiB/s) | 27.3k (107 MiB/s) |
| | Avg / p99 | **124.3 / 223 µs** | 142.5 / 241 µs |
| | p99.90 / p99.95 | 734 / 963 µs | **701 / 889 µs** |
| **4K Mixed 70/30** | Read IOPS / p99 | **11.6k / 1,762 µs** | 11.5k / 1,811 µs |
| | Write avg | 143.5 µs | **129.0 µs** |
| | Write p99 / p99.90 / p99.95 | 570 / 1,369 / 1,762 µs | **510 / 1,205 / 1,582 µs** |
| | Write max spike | 48.3 ms | **34.4 ms** |

Under light pure random reads (`psync`, 4 threads), stock `ssg` reaches higher peak IOPS (+14%) due to lower per-request overhead. Once warmed up, `ADIOS 4.0.0-rc1` pulls ahead on extreme tail latency (`p99.90`/`p99.95`) and shows consistently lower write latency and spikes under mixed read/write load.

## Notes

- Applies `adios` to `sda`, `sdb`, and `sdc` once loaded.
- Fixed module ID (`adios_a245f`), so updates don't create duplicates.
- Does not touch `persist.*` properties or `settings put`.
- `Permission denied` when reading write-only `reset_*` nodes is normal.
- **Known limitation (`ADIOS 4.0.0-rc1` on `SM-A245F`):** `/sys/block/sdc/queue/iosched/flows` currently stays in a single `be 0 weight 4` flow even when a background process runs with `ionice -c 3` (`Idle`), likely due to Android `cgroup v1` / storage stack layering or out-of-tree build stubs. The adaptive cost model and reader waiting still work.
- Uninstalling restores `ssg` on `sda`, `sdb`, and `sdc`.

## Build Changes

Adapted from upstream to build out-of-tree against stock A24 `module_versions` symbol CRCs and KCFI:
- Symbols not exported by the device kernel are replaced or stubbed, so behavior may differ slightly from upstream.
- Compiled specifically for the stock A24 `6.12.69` kernel binary (not a fork with custom scheduler algorithm changes).

## Reporting Bugs

Open an issue with your `uname -r`, the steps to reproduce, and the output of `su -c dmesg` taken right after the problem. If the phone rebooted, attach any logs from `/sys/fs/pstore`.

## Credits & License

- Original scheduler by Masahito Suzuki: [firelzrd/adios](https://github.com/firelzrd/adios)
- Licensed under GPL-2.0, see `LICENSE`.
