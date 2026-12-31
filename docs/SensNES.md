# SensNES

Nintendo Entertainment System for the Volvo Sensus head unit, built on the
fceumm core (libretro).

## Playing

1. Put `.nes` ROMs on a FAT32-formatted USB stick.
2. Plug it into the car's USB port and start SensNES from its tile.
3. Pick a ROM in the file list — saves live on the head unit.

## Controller

Plug a **wired Xbox One pad** into the USB port — it works in-car, also
through a USB hub. The on-screen gamepad is always there as a fallback.
(The phone-as-controller experiment is on the back burner; the wired pad is
the way for now.)

The pad driver `gamepad.dll` is
[sensus-gamepad](https://github.com/AYastrebov/sensus-gamepad) by AYastrebov
(MIT) — full credits in the app package's `THIRD-PARTY.md`.

## Supported units

Tested in-car on IHU 3.2; also runs on 3.0 (tested on a computer).

Source (GPL-2.0): <https://github.com/pengee/SensNES>
