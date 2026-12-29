# ADIOS I/O Scheduler (A24)

Out-of-tree **ADIOS** (Adaptive Deadline I/O Scheduler) kernel module packaged for KernelSU / Magisk on the Samsung Galaxy A24 (MT6789).

## Why ADIOS

- **Latency-aware scheduling**: Builds an adaptive latency model directly from your storage behavior to keep read/write latency predictable instead of using fixed static timeouts.
- **Better responsiveness under heavy I/O**: Prioritizes interactive reads over background writes and discards, reducing UI stutter when apps install, update, or write cache.
- **Low overhead & self-tuning**: Lightweight enough for daily UFS 2.2 usage and automatically adapts to actual device throughput over time.
- **Standalone & temproot-safe**: Loads cleanly without extra helper modules at runtime and makes no permanent system changes.

## Tested Firmware

- Kernel: `6.12.69-android16-6-abA245FXXSEGZK2-4k`
- Tested on: SM-A245F (Android 17 / One UI 9, KernelSU Temproot)

`customize.sh` checks `uname -r` before installing and aborts on mismatched kernels to avoid crashes or bootloops.

## Installation

### Fresh Install
1. Download the latest module zip from [Releases](https://github.com/zxxyall/adios-a24-scheduler/releases/latest).
2. Flash via KernelSU or Magisk Manager.
3. Perform a **soft reboot**.
4. If `adios` is still not active or fails to load, do a **full reboot** and re-enable **temproot**.

### Updating
1. Flash the newer module zip over the existing one (updates in place automatically).
2. Perform a **full reboot** first so the previous module instance is unloaded cleanly.
3. Re-enable **temproot** — `adios` will load and apply automatically.

## Verify (Terminal / Termux)

If you don't use a kernel manager app, open Terminal or Termux and run:

```sh
su
for d in sda sdb sdc; do echo "$d: $(cat /sys/block/$d/queue/scheduler)"; done
```

If **`[adios]`** appears in brackets for `sda`, `sdb`, and `sdc`, the scheduler is active.

## Notes

- Applies `adios` to `sda`, `sdb`, and `sdc` automatically once loaded.
- Uses a fixed module ID (`adios_a245f`) so future updates overwrite the existing module without duplicates.
- Does not touch `persist.*` properties or `settings put` (safe for temproot).
- Write-only sysfs nodes (such as `reset_*` tunables on some builds) returning `Permission denied` when read by kernel manager apps is normal.
- Uninstalling restores `ssg` on `sda`, `sdb`, and `sdc`.

## Build Changes

The source is adapted to compile cleanly out-of-tree against the stock Galaxy A24 kernel CRC tables (`module_versions`) and KCFI constraints, replacing or stubbing kernel symbols absent from the device's exported symbol tables while keeping runtime behavior intact.

## Credits

- Masahito Suzuki — [firelzrd/adios](https://github.com/firelzrd/adios) (GPL-2.0)
