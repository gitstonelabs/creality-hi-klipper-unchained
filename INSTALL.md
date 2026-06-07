# Install

This repo is a complete Klipper tree. There are two ways to use it.

## Replace your Hi's Klipper

On a Hi running Creality's stock image, the Klipper tree lives at `/usr/share/klipper`. Back up the stock `klippy/extras/*.cpython-39.so` first, then replace the tree (or just `klippy/`) with this one and restart Klipper. The open modules load under the same `[section]` names the stock config already uses, so no `printer.cfg` change is needed. Klipper rebuilds `chelper` on first start.

Revert by restoring the stock tree from your backup.

## Run it as your Klipper from scratch

Clone this repo and point Moonraker or your Klipper service at this `klippy/`. The host builds `chelper` on start. The `config/` directory holds Creality's per-model profiles; `F018` is the Hi. Start from the profile that matches your printer.

## One bus owner per port

If you enable `creality_cfs` (the standalone CFS driver) do not also let `serial_485` own the same `/dev/ttyS5`. Pick one owner per serial port.

## Module maturity

Read `NOTICES.md` and the per-module headers before trusting a module on hardware. `serial_485` and `creality_cfs` are the mature ones; `motor_control` and `box` need their ready-handler I/O deferred before they are deploy-safe; `prtouch_v3` is unproven on hardware.
