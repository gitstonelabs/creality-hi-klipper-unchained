# Changelog

## [Unreleased]

### Added

- **`klippy/extras/prtouch_v3.py`: synced the complete hardware-validated open ProTouch v3 reimplementation** (byte-identical to the canonical `creality-klipper-unlocked` copy). Stock-equivalent for NOZZLE_CLEAR / G28 / ZHOME on the live Hi.

### Changed

- **`klippy/extras/box.py`, `klippy/extras/motor_control.py`: synced the CFS open-stack connect, deploy-safety, and func-code-confirm changes** from canonical. Offline-verified, hardware-pending (the open CFS stack is reverted/stashed on the printer; stock CFS is live).
- **`klippy/extras/motor_control.py`: synced the `push`-defaults-ON change** from canonical (byte-identical). The 2026-06-18 stock-HW capture wire-validated the FOC param idx-to-name map against both live servos (X `0x81` + the RMA-replaced Y `0x82`), so the open port re-pushes the validated tune at ready like stock, writing only differing params; set `push:0` to keep the flashed tune.

### Security

- **Replaced private dev-LAN IPs and a debug host with placeholders** in the chelper build helpers (`make_T113arm.sh`, `make_mips.sh`, `shaper_calibrate_c/auto_mips.sh` now use `<PRINTER_IP>`) and `klippy/extras/timer_read.py` (now `<DEBUG_HOST_IP>`). Set your own values before use.

### Verified

- **Current against stock Hi_Klipper V1.1.0.50** (released 2025-11-07; diffed 2026-06-17). The published OTA and the IMAGEWTY recovery image for V1.1.0.50 were extracted and compared to this fork. Creality's own open modules (`auto_addr`, `external_material`, `io_remap`, `base_info`) are byte-identical, all six `.cpython-39.so` wrapper blobs are MD5-unchanged from the baseline these ports replaced, and the stock CFS firmware in the OTA (`cfs0_050_G32` / `cfs0_000_113`, nozzle `noz0_110_G30`, mcu `mcu0_110_G32`) matches what the ports were validated against. No new module or newly-readable func code. The fork tracks the latest stock release.

## [0.1.0] - 2026-06-05

Initial fork. Creality's deployed Hi Klipper tree with the five genuinely closed `*.cpython-39.so` wrapper blobs replaced by open Python of the same Klipper section names (box, serial_485, motor_control, prtouch_v3, filament_rack), plus the added `creality_cfs` driver. The `prtouch_v2` blob and its orphaned loader were removed, since they are not used on the Hi. Creality's already-open modules (`auto_addr`, `external_material`, `steer`, `io_remap`) are kept as Creality's own source; the redundant compiled `.so` and the Cython intermediate for steer were dropped. No Creality binaries remain; Klipper's own `chelper` C helpers stay as source. Module maturity is mixed and stated per module, and nothing here is verified on hardware.
