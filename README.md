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
| | Avg latency | **0.13 ms** | 0.14 ms | 0.14 ms |
| | p99 / p99.95 | 0.27 / 1.40 ms | **0.23 / 0.78 ms** | 0.25 / 1.07 ms |
| **4K Mixed 70/30** | Read IOPS (BW) | 11.3k (44.0 MiB/s) | 11.2k (43.7 MiB/s) | **11.4k** (44.7 MiB/s) |
| | Read p99 / max | 1.86 / 9.12 ms | 1.86 / 5.88 ms | **1.83 / 3.46 ms** |
| | Write IOPS (BW) | 4,862 (19.0 MiB/s) | 4,835 (18.9 MiB/s) | **4,939** (19.3 MiB/s) |
| | Write avg / p99 / p99.95 | 0.15 / 0.59 / 2.18 ms | 0.14 / 0.55 / 4.15 ms | **0.13 / 0.52 / 1.86 ms** |
| **FG Read vs BG Write** | IOPS (BW) | 2,546 (9.95 MiB/s) | 1,739 (6.80 MiB/s) | **17.3k** (67.7 MiB/s) |
| | Avg latency | 0.78 ms | 1.15 ms | **0.11 ms** |
| | p99 / p99.95 | 3.52 / 5.93 ms | 4.49 / 5.93 ms | **0.21 / 1.00 ms** |

Under a quiet single-stream random read, stock `ssg` hits higher peak IOPS (`31.1k` vs `27.7k`) due to lower per-request overhead, while both ADIOS versions maintain tighter tail latency. Under mixed 70/30 I/O, `v2.0-rc4` leads every latency and write metric. Under heavy background writes (`ionice -c 3`), `v2.0-rc4` delivers **6.79×** the read IOPS of `ssg` (**9.95×** `ADIOS 3.3.0`) with **16.9× lower p99 latency** (`0.21 ms` vs `3.52 ms`).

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
