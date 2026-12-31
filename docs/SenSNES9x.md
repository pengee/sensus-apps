# SenSNES9x

Super Nintendo Entertainment System for the Volvo Sensus head unit, built on
the snes9x2010 core (libretro). A separate app from SensNES — own tile, own
saves.

## Playing

1. Put `.sfc` / `.smc` ROMs on a FAT32-formatted USB stick.
2. Plug it into the car's USB port and start SenSNES9x from its tile.
3. Pick a ROM in the file list — SRAM saves live on the head unit.

## Controller

Plug a **wired Xbox One pad** into the USB port — it works in-car, also
through a USB hub. The on-screen pad carries Super Famicom keycap colours.
(The phone-as-controller experiment is on the back burner; the wired pad is
the way for now.)

The pad driver `gamepad.dll` is
[sensus-gamepad](https://github.com/AYastrebov/sensus-gamepad) by AYastrebov
(MIT) — full credits in the app package's `THIRD-PARTY.md`.

## Supported units

Tested in-car on IHU 3.2; also runs on 3.0 and 3.1.

Source: <https://github.com/pengee/SenSNES9x> (Snes9x licence — personal,
non-commercial use).
