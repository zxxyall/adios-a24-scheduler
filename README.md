# ADIOS I/O Scheduler (A24)

> ⚠️ **Beta.** Use at your own risk and back up your data first.

Out-of-tree **ADIOS** (Adaptive Deadline I/O Scheduler) kernel module packaged for **KernelSU (temproot)** on the Samsung Galaxy A24 (`MT6789`).

## Why ADIOS

- **Latency-aware scheduling:** Learns a latency model from your storage and adapts request deadlines to it.
- **Real I/O priority classes (`rt` / `be` / `idle`):** Reads `rq->bio->bi_ioprio` so background `ionice -c 3` writes stay isolated from foreground reads.
- **Responsiveness under heavy I/O:** Favors reads and synchronous requests, cutting UI stutter during installs, updates, or heavy background activity.
- **Tuned for UFS 2.2:** Ships with `window=24 ms` (with a 2× solo-flow burst boost to `48 ms`), `target_read=1 ms`, and `read_priority=18` baked in.
- **Temproot-friendly:** Auto-applies via `service.sh`, needs no extra helper modules, and makes no permanent system changes.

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

**Updating:** flash the new zip over the old one, do a **full reboot**, then re-enable temproot (a loaded `.ko` cannot be replaced by soft reboot alone).

## Verify

```sh
su
for d in sda sdb sdc; do echo "$d: $(cat /sys/block/$d/queue/scheduler)"; done
cat /sys/block/sdc/queue/iosched/adios_version
```

`[adios]` in brackets means it is active.

## Runtime Check & Benchmarks

Tested on `SM-A245F` (`sdc`, UFS 2.2, `11 GB` free storage) using `fio` (`--direct=1 --ioengine=psync --bs=4k --time_based --runtime=12`):
- **`[1]` 4K RandRead (solo-flow):** `256M`, 4 jobs
- **`[2]` 4K Mixed 70/30:** `256M`, 4 jobs
- **`[3]` FG Read vs BG Write:** `128M` 4K RandRead (2 jobs) against a concurrent `ionice -c 3` `128M` 64K RandWrite

| Workload | Metric | `ssg` (stock) | `ADIOS 3.3.0` | `ADIOS 4.0.0-rc1` (`v2.0-rc4`) |
| --- | --- | :---: | :---: | :---: |
| **4K RandRead** | IOPS (BW) | **31.1k** (121 MiB/s) | 28.2k (110 MiB/s) | 27.7k (108 MiB/s) |
| | Avg latency | **125.04 µs** | 138.17 µs | 140.42 µs |
| | p99 / p99.95 | 269 / 1,401 µs | **233 / 775 µs** | 249 / 1,074 µs |
| **4K Mixed 70/30** | Read IOPS (BW) | 11.3k (44.0 MiB/s) | 11.2k (43.7 MiB/s) | **11.4k** (44.7 MiB/s) |
| | Read p99 / max | 1,860 / 9,122 µs | 1,860 / 5,882 µs | **1,827 / 3,456 µs** |
| | Write IOPS (BW) | 4,862 (19.0 MiB/s) | 4,835 (18.9 MiB/s) | **4,939** (19.3 MiB/s) |
| | Write avg / p99 / p99.95 | 151.52 / 594 / 2,180 µs | 141.45 / 553 / 4,146 µs | **130.44 / 515 / 1,860 µs** |
| **FG Read vs BG Write** | IOPS (BW) | 2,546 (9.95 MiB/s) | 1,739 (6.80 MiB/s) | **17.3k** (67.7 MiB/s) |
| | Avg latency | 781.09 µs | 1,145.81 µs | **111.63 µs** |
| | p99 / p99.95 | 3,523 / 5,932 µs | 4,490 / 5,932 µs | **208 / 1,004 µs** |

Under a quiet single-stream random read, stock `ssg` hits higher peak IOPS (`31.1k` vs `27.7k`) due to lower per-request overhead, while both ADIOS versions maintain tighter tail latency. Under mixed 70/30 I/O, `v2.0-rc4` leads every latency and write metric. Under heavy background writes (`ionice -c 3`), `v2.0-rc4` delivers **6.79×** the read IOPS of `ssg` (**9.95×** `ADIOS 3.3.0`) with **16.9× lower p99 latency** (`208 µs` vs `3,523 µs`).

## Notes

- Applies `adios` automatically to `sda`, `sdb`, and `sdc` on load (no manual Action button required).
- Fixed module ID (`adios_a245f`), so updates overwrite cleanly without duplicates.
- Does not touch `persist.*` properties or `settings put`.
- `/sys/block/sdc/queue/iosched/flows` cleanly separates `rt`, `be`, and `idle` classes (`ionice -c 3` routes to `idle`).
- `Permission denied` when reading write-only `reset_*` nodes is normal.
- Uninstalling restores `ssg` on `sda`, `sdb`, and `sdc`.

## Build Changes

Adapted from upstream to build out-of-tree against stock A24 `6.12.69` symbol CRCs and KCFI:
- Patches symbol CRCs in both `__versions` and `__version_ext_crcs` (`CONFIG_EXTENDED_MODVERSIONS`).
- Classifies I/O priority via `rq->bio->bi_ioprio` inside `adios_classify()` while keeping `adios_limit_depth()` at `ADIOS_BE` (avoids `task_struct`/`io_context` offset mismatches on Samsung's kernel binary).
- Sets tuned UFS 2.2 defaults: `window=24 ms` (2× solo-flow boost to `48 ms` when a single non-idle flow is active), `target_read=1 ms`, and `read_priority=18`.
- Symbols not exported by the device kernel (such as `blkcg` cgroup v2 hooks) are stubbed for Android `cgroup v1`.

## Reporting Bugs

Open an issue with your `uname -r`, the steps to reproduce, and the output of `su -c dmesg` taken right after the problem. If the phone rebooted, attach any logs from `/proc/last_kmsg` or `/sys/fs/pstore`.

## Credits & License

- Original scheduler by Masahito Suzuki: [firelzrd/adios](https://github.com/firelzrd/adios)
- Licensed under GPL-2.0, see `LICENSE`.
