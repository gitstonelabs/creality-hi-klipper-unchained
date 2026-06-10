# Changelog

## [Unreleased]

### Added

- **`klippy/extras/prtouch_v3.py`: synced the complete hardware-validated open ProTouch v3 reimplementation** (byte-identical to the canonical `creality-klipper-unlocked` copy). Stock-equivalent for NOZZLE_CLEAR / G28 / ZHOME on the live Hi.

### Changed

- **`klippy/extras/box.py`, `klippy/extras/motor_control.py`: synced the CFS open-stack connect, deploy-safety, and func-code-confirm changes** from canonical. Offline-verified, hardware-pending (the open CFS stack is reverted/stashed on the printer; stock CFS is live).

### Security

- **Replaced private dev-LAN IPs and a debug host with placeholders** in the chelper build helpers (`make_T113arm.sh`, `make_mips.sh`, `shaper_calibrate_c/auto_mips.sh` now use `<PRINTER_IP>`) and `klippy/extras/timer_read.py` (now `<DEBUG_HOST_IP>`). Set your own values before use.

## [0.1.0] - 2026-06-05

Initial fork. Creality's deployed Hi Klipper tree with the five genuinely closed `*.cpython-39.so` wrapper blobs replaced by open Python of the same Klipper section names (box, serial_485, motor_control, prtouch_v3, filament_rack), plus the added `creality_cfs` driver. The `prtouch_v2` blob and its orphaned loader were removed, since they are not used on the Hi. Creality's already-open modules (`auto_addr`, `external_material`, `steer`, `io_remap`) are kept as Creality's own source; the redundant compiled `.so` and the Cython intermediate for steer were dropped. No Creality binaries remain; Klipper's own `chelper` C helpers stay as source. Module maturity is mixed and stated per module, and nothing here is verified on hardware.
