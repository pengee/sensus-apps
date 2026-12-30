# SensusProbe

A storage-inventory and selective-capture tool for the IHU 3.2 head unit —
made for tinkerers who want to look at (and back up) the unit's own
eMMC/NOR storage. No configuration file is needed: plug in a FAT32 USB
stick, start SensusProbe, tick what you want, press START.

## What it does

- **Inventory** — lists the head unit's storage devices, partitions and
  filesystems, read-only, with live progress.
- **Key census** — reads the device key lanes; checking the KEYS row is the
  consent step.
- **Selective capture** — dumps full NOR or eMMC to the USB stick, sector by
  sector, with per-part CRCs and a session manifest; the result is
  byte-verifiable on a PC. A verified full 3.2 eMMC+NOR capture is proven
  with this tool.

## Heads-up

This is an expert/admin-oriented diagnostic app. It only reads storage —
but the content it dumps is the car's own firmware area, so handle capture
sets responsibly. IHU 3.2 only.

Source: <https://github.com/pengee/SensusProbe>
