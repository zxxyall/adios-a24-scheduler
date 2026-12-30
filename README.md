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
