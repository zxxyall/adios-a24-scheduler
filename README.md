# ADIOS 3.3.0 I/O Scheduler (A24)

Out-of-tree **ADIOS 3.3.0** (Adaptive Deadline I/O Scheduler) kernel module packaged for KernelSU / Magisk on the **Samsung Galaxy A24 (MT6789)**.

## Tested Firmware
- Kernel: `6.12.69-android16-6-abA245FXXSEGZK2-4k`
- Tested on: `SM-A245F` (Android 17 / One UI 9, KernelSU Temproot)

`customize.sh` checks `uname -r` before installing and aborts on mismatched kernels to avoid crashes or bootloops.

## Installation
1. Download `adios_a24_v1.0.zip` from [Releases](../../releases).
2. Flash via KernelSU or Magisk Manager.
3. Perform a **soft reboot**.
4. If `adios` is still not active or fails to load, do a **full reboot** and re-enable **temproot**.

## Notes
- Applies `adios` to `sda`, `sdb`, and `sdc` automatically once loaded.
- Does not touch `persist.*` properties or `settings put` (safe for temproot).
- `reset_bq_stats` and `reset_lat_model` are write-only sysfs nodes (`0200`), so `Permission denied` when read by kernel manager apps is normal.
- Uninstalling restores `ssg` on `sda`, `sdb`, and `sdc`.

## Build Changes
`adios.c` removes symbols absent from the device module CRC tables (`blk_queue_flag_set`, `timer_reduce`, `mempool_create_node_noprof`, `mempool_destroy`) and replaces them with `set_bit`, `timer_pending` + `mod_timer`, and direct `kmem_cache_zalloc`/`kmem_cache_free`.

## Credits
- **Masahito Suzuki** — [firelzrd/adios](https://github.com/firelzrd/adios) (GPL-2.0)
