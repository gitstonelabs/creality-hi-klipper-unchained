# NOTICES

This repository is a fork of Creality's Klipper for the Hi, with the closed binaries opened. There are three layers of authorship and one compliance issue.

## Upstream Klipper

The bulk of this tree is Klipper, copyright Kevin O'Connor and the Klipper contributors, licensed GPL-3.0. Upstream is at https://github.com/Klipper3d/klipper. Klipper's own `chelper` C helpers are included as source and rebuild on install.

## Creality's fork

Creality modified Klipper for the Hi: the patched `probe.py` and `homing.py`, the `config/` profiles, and the printer-specific extras. That fork is GPL-3.0 and is published as compiled artifacts in `CrealityOfficial/Hi_Klipper`. Creality's patched Python, including the open extras they did ship as source (`auto_addr`, `external_material`, `steer`, `io_remap`), is kept here as Creality wrote it, attributed to Creality.

## The compliance issue, stated plainly

Five of the `klippy/extras` modules were conveyed only as compiled `*.cpython-39.so` wrappers under GPL-3.0 with no corresponding source anywhere: `box`, `serial_485`, `motor_control`, `prtouch_v3`, and `filament_rack`. GPL-3.0 Section 6 requires the corresponding source for any conveyed object code. A source request was filed with Creality twice and went unanswered, so the source for those five was reconstructed. This is cross-checked across Creality's models: none of the five have `.py` source in the Hi tree, in `CrealityOfficial/K1_Series_Klipper`, or in `CrealityOfficial/K2_Series_Klipper`, which ships them all as `.so`. `prtouch_v2` is deliberately not on this list: Creality shipped its source openly as `prtouch_v2_wrapper.py` in `K1_Series_Klipper`, and it is unused on the Hi regardless. The K2's identical compiled-without-source release of these modules is already a publicly documented GPLv3 violation.

To be precise about scope: `steer`, `auto_addr`, and `external_material` are NOT part of that complaint. Creality shipped their `.py` source in the tree (`steer_wrapper.py`, `auto_addr_wrapper.py`, `external_material_wrapper.py`), so they are open already and are kept here as Creality's own code.

## The open modules

The five closed `.so` are replaced in `klippy/extras/` by open Python of the same Klipper section names. They are a clean-room reimplementation: written from observed RS485 and firmware behavior and from reverse-engineered protocol, not from any Creality source, because none was provided. `creality_cfs.py` is an added open CFS driver. No Creality binary remains in the tree; the only `.so` is Klipper's own `chelper`, which ships with source.

## Provenance review

One path in `box.py` is flagged for a closer clean-room review before any public release. That review is the owner's gate; this tree is not published.
