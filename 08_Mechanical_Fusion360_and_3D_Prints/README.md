# 08 — Mechanical: Fusion 360 & 3D Prints

[← 07 Stencil & Reflow](../07_Stencil_and_Reflow_Assembly/README.md) · [Main README](../README.md) · Next: [09 — AI Workflow →](../09_AI_Workflow_Claude_Code_and_Audits/README.md)

**Dates:** April 2026 (first chassis) to September 2026 (Proto 2, reverse-engineered from the Chovery) · **Tools:** Fusion 360, Cura, FDM printer

The mechanical side had one job that turned out to be the hardest in the whole project: **build a sealed vacuum chamber that's light enough for suction to hold the robot on vertical glass.** This is where the project ended. See [10 — Why Archived](../10_Why_Archived/README.md).

## Proto 2: Chovery-derived chassis (Fusion 360, September 2026)

<img src="media/IMG_5471.jpg" width="55%" align="right" alt="Fusion 360 Proto 2 and printed parts">

The second chassis prototype (`MAIN_PROTO_2_VAC_CHAMBER` in Fusion) was modeled directly from the [teardown measurements](../02_Reverse_Engineering_Chovery_CL-1/README.md):

- **Stadium/pill-shaped lower chassis** following the Chovery's outline, with screw bosses around the perimeter and internal ribbing
- **`WS_TOPPER`:** a blower top/volute adapter with a widened hole to fit the **WS7040** blower outlet
- **`LID_TAKE_2`:** the second iteration of the top lid
- **Printed parts (photo, bottom):** an **orange spoked pad-drive disc** with perimeter latch tabs, modeled on the Chovery's cleaning ring and rotating pad, and the **black chassis half** with the blower pocket

<br clear="right">

## First chassis: rectangular vacuum chamber (April 2026)

These STLs are the first full chassis built around the drive motors and blower. Click any STL on GitHub to rotate it in the built-in 3D viewer.

| Part | Preview | Size (mm) | Purpose |
|---|---|---|---|
| [`VAC_CHAMBER_WCR.stl`](stl/VAC_CHAMBER_WCR.stl) | <img src="previews/VAC_CHAMBER_WCR.png" width="260"> | 112 × 236 × 83 | Main open-top box: the electronics bay and sealed plenum the blower evacuates. Flange lip for the lid, internal bosses |
| [`Rotating_Chamber_WCR_FINAL.stl`](stl/Rotating_Chamber_WCR_FINAL.stl) | <img src="previews/Rotating_Chamber_WCR_FINAL.png" width="260"> | Ø 106 × 37.6 | Rotating pad chamber: an open-bottom suction cup, driven through a 3-spoke hub by the worm motor. Its Ø 106 mm matches the Chovery's **Ø 108.8 mm** pad opening |
| [`Lid_WCR_FINAL.stl`](stl/Lid_WCR_FINAL.stl) | <img src="previews/Lid_WCR_FINAL.png" width="260"> | 100 × 224 × 8 | Flat lid with the blower port, a bossed shaft hole, and perimeter screw holes |

## Design constraints from the gameplan

| Constraint | Target |
|---|---|
| Printer | 220 × 220 mm consumer FDM bed, max single part ~200 mm |
| Material | PETG (UV-resistant, dimensionally stable) |
| Walls | 3 mm structural, 1.5 mm cosmetic |
| **Sealing surfaces** | **No support material on suction-sealing faces. Every leak is suction lost** |
| Pad bearings | 608ZZ press-fit housings |
| Edge sensors | Recessed 3–5 mm from the glass (IR breakout boards) |
| PCB mount | 1× M3 + a printed edge slot (see [section 05](../05_PCB_Layout_KiCad_Pcbnew/README.md)) |
| Safety rope anchor | Structural, rated 150 kgf like the original |

## Off-board hardware that sets the size of the chassis

| Part | Size / mass |
|---|---|
| WS7040 blower | 70 × 70 × 37.5 mm (+ ~50 × 40 mm driver board) |
| JGY370 worm motors ×2 | 370-can worm gearbox, 90° output |
| 4S 1800 mAh LiPo | 64 × 36 × 35 mm, **186 g** |
| Main PCB | 70.5 × 85 mm |

> **Note:** only the exported STLs listed above were in my project files. The Fusion 360 source (`.f3d`) and the Proto 2 STLs aren't in this repo.
