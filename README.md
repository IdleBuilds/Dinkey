# Dinkey

Open-source split keyboard series by [Idle Builds](https://idlebuilds.com). Column-staggered, low-profile, wireless-first. Built around Kailh Choc V1 switches and the nice!nano v2.

---

<p align="center">
  <img src="docs/images/dinkey_3230_30key.png" width="49%">
  <img src="docs/images/dinkey_3230_32key.png" width="49%">
</p>
<p align="center">
  <em>Dinkey 32|30 — 30-key config (left) and 32-key config (right). Same PCB, same firmware.</em>
</p>
<p align="center">
  <img src="docs/images/dinkey_34_zmk.png" width="80%">
</p>
<p align="center">
  <em>Dinkey 34 — 34-key wireless split. 3×5 column stagger + 2 thumb keys per side.</em>
</p>

---

## Boards

| Board | Keys | Layout |
|---|---|---|
| Dinkey 34 | 34 | 3×5 column stagger + 2 thumb keys per side |
| Dinkey 32\|30 | 30–32 | 3×5 column stagger + 2 thumb keys + modular 4th pinky column |


### Dinkey 32|30 — Modular Pinky Column

The 32|30 PCB has a 4th pinky column wired to accept one or two switches. Populate both for 32 keys, one for 30 — no firmware changes, no reflash. The firmware matrix handles both configurations identically.

---

## Firmware

| Board | ZMK (wireless) | QMK (wired) | Vial (wired) |
|---|---|---|---|
| Dinkey 34 | [zmk-config-dinkey_34](https://github.com/IdleBuilds/zmk-config-dinkey_34) | [`qmk/dinkey34/`](./qmk/dinkey34) | [`vial-qmk/dinkey34/`](./vial-qmk/dinkey34) |
| Dinkey 32\|30 | [zmk-config-dinkey_32_30](https://github.com/IdleBuilds/zmk-config-dinkey_32_30) | [`qmk/dinkey32_30/`](./qmk/dinkey32_30) | [`vial-qmk/dinkey32_30/`](./vial-qmk/dinkey32_30) |


The 34 and 32|30 have separate firmware — different PCB routing produces different physical layout definitions for ZMK Studio. The repos are not interchangeable.

ZMK config repos (34 and 32|30) include GitHub Actions CI — fork and push to build firmware without a local toolchain. See each repo's README for flashing instructions.

**QMK PR status:** Dinkey 34 merged into QMK main. Dinkey 32|30 PR pending merge. Until merged, copy the board folder from `qmk/` into your local QMK installation under `keyboards/idlebuilds/`. Full instructions: [`qmk/README.md`](./qmk/README.md).

**Vial PR status:** Pending upstream merge. Same process from `vial-qmk/`. Full instructions: [`vial-qmk/README.md`](./vial-qmk/README.md).

---

## Schematics

Schematic reference images and KiCad source files are in [`kicad/`](./kicad).

| Board | Schematic | KiCad Source |
|---|---|---|
| Dinkey 34 | [`kicad/dinkey_34/schematic.png`](./kicad/dinkey_34/schematic.png) | — |
| Dinkey 32\|30 | [`kicad/dinkey_32_30/schematic.png`](./kicad/dinkey_32_30/schematic.png) | [`dinkey_32_30_v1.kicad_sch`](./kicad/dinkey_32_30/dinkey_32_30_v1.kicad_sch) |


---

## Hardware Specs

|  | Dinkey 34 | Dinkey 32\|30 |
|---|---|---|
| Keys | 34 | 30 or 32 |
| MCU (wireless) | nice!nano v2 (nRF52840) | nice!nano v2 (nRF52840) |
| MCU (wired) | Pro Micro (ATmega32U4) | Pro Micro (ATmega32U4) |
| MCU socket | Mill-Max low profile (hotswap) | Mill-Max low profile (hotswap) |
| Switches | Kailh Choc V1 (hotswap) | Kailh Choc V1 (hotswap) |
| Display (wireless) | nice!view (hotswap) | nice!view (hotswap) |
| Display (wired) | 128×32 OLED (optional) | 128×32 OLED (optional) |
| Battery | 110mAh LiPo | 110mAh LiPo |
| Split (wireless) | BLE, no TRRS | BLE, no TRRS |
| Split (wired) | TRRS | TRRS |
| Handedness | `MASTER_LEFT` | `MASTER_LEFT` |

---

## Repo Structure

```
kicad/
  dinkey_34/          ← Schematic PNG
  dinkey_32_30/       ← Schematic PNG + KiCad source
  dinkey_36/          ← Schematic PNG
  dinkey_42/          ← Schematic PNG
  dinkey_52/          ← Schematic PNG
qmk/
  README.md           ← Setup and flashing instructions
  dinkey34/           ← QMK keyboard definition
  dinkey32_30/        ← QMK keyboard definition
vial-qmk/
  README.md           ← Setup and flashing instructions
  dinkey34/           ← Vial keyboard definition
  dinkey32_30/        ← Vial keyboard definition
zmk/
  zmk-config-dinkey_34/     ← ZMK source (see standalone repo above)
  zmk-config-dinkey_32_30/  ← ZMK source (see standalone repo above)
docs/images/          ← Board photos
assets/               ← ZMK Studio screenshots
```

---

## Build Guide

Full assembly instructions at [idlebuilds.com/build-guide](https://idlebuilds.com/build-guide).

---

## Links

- [idlebuilds.com](https://idlebuilds.com)
- [zmk-config-dinkey_34](https://github.com/IdleBuilds/zmk-config-dinkey_34)
- [zmk-config-dinkey_32_30](https://github.com/IdleBuilds/zmk-config-dinkey_32_30)
- [ZMK docs](https://zmk.dev/docs) · [ZMK Studio](https://studio.zmk.dev)
- [QMK docs](https://docs.qmk.fm) · [QMK Toolbox](https://github.com/qmk/qmk_toolbox/releases)
- [Vial](https://get.vial.today)

---

## License

Firmware: GPL-2.0
