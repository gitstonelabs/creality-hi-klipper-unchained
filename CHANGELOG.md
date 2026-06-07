# Changelog

## [0.1.0] - 2026-06-05

Initial fork. Creality's deployed Hi Klipper tree with the five genuinely closed `*.cpython-39.so` wrapper blobs replaced by open Python of the same Klipper section names (box, serial_485, motor_control, prtouch_v3, filament_rack), plus the added `creality_cfs` driver. The `prtouch_v2` blob and its orphaned loader were removed, since they are not used on the Hi. Creality's already-open modules (`auto_addr`, `external_material`, `steer`, `io_remap`) are kept as Creality's own source; the redundant compiled `.so` and the Cython intermediate for steer were dropped. No Creality binaries remain; Klipper's own `chelper` C helpers stay as source. Module maturity is mixed and stated per module, and nothing here is verified on hardware.
