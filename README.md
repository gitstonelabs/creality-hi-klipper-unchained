# creality-hi-klipper-unchained

Creality's own Klipper for the Hi, with the closed binaries opened. Creality ships the Hi's Klipper as a fork of upstream Klipper plus a set of `klippy/extras` modules, some open Python and some compiled `*.cpython-39.so` wrappers under GPL-3.0 with no corresponding source. This repo is that same Klipper tree with the genuinely closed wrappers replaced by open Python, so you can read, run, and modify the whole stack.

It is a complete, forkable Klipper tree: clone it, point your Hi at it, and you have Creality's printer logic with nothing compiled-and-closed in the path. If you only want the open modules to drop into a stock or mainline Klipper install instead of the whole tree, use the companion repo `creality-klipper-unlocked`.

## What changed from Creality's tree

Five modules in `klippy/extras/` were shipped only as compiled `*.cpython-39.so` with no source: `box`, `serial_485`, `motor_control`, `prtouch_v3`, and `filament_rack`. Those are replaced here by open Python of the same Klipper section names, and the blobs are removed. `prtouch_v2` was also closed but is unused on the Hi (F018), so its blob and thin loader were dropped; port it if you run an older model.

Everything else stays as Creality shipped it. `auto_addr`, `external_material`, and `steer` were already open: Creality included their `.py` source (the `*_wrapper.py` files), so those keep Creality's own code, and only the redundant compiled `.so` and a Cython intermediate were removed. `io_remap` was already open too. Klipper's own `chelper` C helpers stay as source and rebuild on install, so no compiled Creality binary remains in the tree.

## Module status

The replacement modules vary in maturity. `serial_485` and `creality_cfs` are beta; `prtouch_v3` is byte-validated offline but unproven on hardware; `motor_control` and `box` carry a known ready-handler bus-I/O issue and are not deploy-safe until that I/O is deferred; `filament_rack` is a stub. Creality's own retained modules (`auto_addr`, `external_material`, `steer`, `io_remap`) are their shipped code. Read the per-module headers in `klippy/extras/`.

## License and provenance

Upstream Klipper is GPL-3.0 (Kevin O'Connor and contributors). Creality's fork and its modules are GPL-3.0. The replacement modules here are a clean-room reimplementation written from observed behavior and reverse-engineered protocol, never from Creality's source. See `NOTICES.md`.
