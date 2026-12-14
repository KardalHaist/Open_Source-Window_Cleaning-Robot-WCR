# 01 — Inspiration & Early Prototype (MVP)

[← Back to main README](../README.md) · Next: [02 — Reverse Engineering →](../02_Reverse_Engineering_Chovery_CL-1/README.md)

**Project start:** 18 January 2026 (approximate, from the earliest project file) · **Timeframe:** January to April 2026

## The spark: a single-fan rolling WCR

The project started with a **wall-climbing glass robot concept** from a project guide ([`MVP_PROJECT_GUIDE_Wall_Climbing_Glass.pdf`](MVP_PROJECT_GUIDE_Wall_Climbing_Glass.pdf)). It's a flat plate on **four wheels with one large ducted propeller** in the middle. The propeller pushes air away from the glass, and the reaction thrust presses the robot against the window.

> ⚠️ **I did not design this concept.** It's the design that inspired me, shown here for credit and context.

| Concept block diagram (front view) | Concept 3D view | Propeller + motor detail (my markup) |
|---|---|---|
| <img src="media/IMG_4428.jpg" width="260"> | <img src="media/IMG_4429.jpg" width="260"> | <img src="media/MVP_WINDOW_CLEANING_VIEW.png" width="260"> |

### Why a ducted fan works, and why it pushed me toward suction

A ducted propeller produces thrust `T`, which becomes the normal force against the glass. To stay on a vertical window, friction has to carry the robot's weight:

```
μ · T ≥ m · g      →      T ≥ m·g / μ
```

With rubber wheels on glass (μ ≈ 0.6–0.8) and a ~1 kg robot, you need roughly **12–16 N of continuous thrust**. That's a large, loud, power-hungry propeller. A sealed vacuum skirt gets the same normal force from `F = ΔP · A` at much lower airflow, which is why every commercial WCR (including the Chovery I later tore down) uses a **centrifugal blower + sealed chamber**. This comparison is what pushed the project from "propeller" to "suction".

## My MVP prints

I modeled a ducted-fan shroud/base in Fusion 360 and sliced it in Cura (20 % infill, Generic PLA):

| Cura slice of the MVP duct ring | Ribbed MVP base (STL preview) | Files |
|---|---|---|
| <img src="media/IMG_4426.jpg" width="260"> | <img src="media/MVP_ribbed_preview.png" width="300"> | [`mvp_stl/MVP_3D_Print_WCR_For_Cura.stl`](mvp_stl/MVP_3D_Print_WCR_For_Cura.stl) — 140.5 × 225 × 37.5 mm<br>[`mvp_stl/MVP_3D_Print_WCR_WITH_RIBS_FROM_FUSION.stl`](mvp_stl/MVP_3D_Print_WCR_WITH_RIBS_FROM_FUSION.stl) — same envelope with stiffening ribs added in Fusion |

## Bench testing the movement and suction hardware

Next I tested the motion and suction parts on the bench: **25GA-370 geared DC motors**, a **centrifugal blower**, and small DC-motor drivers:

| Bench test: 25GA-370 gear motors + driver | 25GA-370 motor model |
|---|---|
| <img src="media/IMG_4838.jpg" width="320"> | [`25GA-370_test_motor/`](25GA-370_test_motor/) — STEP + STL model and a dimensioned datasheet ([PDF](25GA-370_test_motor/370_Motor_Datasheet_with_Dimension.pdf)). I used these to design motor mounts in Fusion. |

### Video: breadboard motor test

[![Early-stage breadboard test video](media/IMG_4828_video_thumbnail.jpg)](media/IMG_4828_early_stage_compressed.mp4)

▶️ **[Watch the video (MP4, 3:44)](media/IMG_4828_early_stage_compressed.mp4)**: the breadboard version of the V1 schematic below, with an Arduino Nano driving a JGA25 12 V gear motor through a TB6612FNG breakout. *(Compressed from the 427 MB original to 720p so it fits on GitHub.)*

## First schematics (12 V, Arduino Nano + TB6612FNG)

Before the "real" board, I drew two KiCad schematics for a 12 V prototype. They're my first Eeschema work, and the later 24 V design grew out of them.

### V1: Arduino Nano + TB6612FNG + 2 DC motors

![V1 schematic](early_schematics/V1_Nano_TB6612_DC_Motors.png)

### V2: adds the WS7040 brushless blower, its driver, and a power distribution board

![V2 schematic](early_schematics/V2_Nano_TB6612_WS7040_Blower.png)

| Block | Implementation in the 12 V prototype |
|---|---|
| MCU | Arduino Nano v3 (ATmega328P). PWM on D3/D6/D10, direction on D4/D5/D7/D8, blower enable on D11 |
| Motor driver | **TB6612FNG** dual H-bridge (VM max 15 V, ~1.2 A/ch), driving two DC gear motors |
| Blower | **WS7040** 3-phase BLDC blower with its **WS driver board** (U/V/W phases, Hall HU/HV/HW, PWM speed input, F/R, FG speed feedback) |
| Power | 12 V tethered supply, **15 A fuse**, 1000 µF bulk cap, and a power distribution board with 12 V and 5 V-buck outputs |

**Lesson carried forward:** the TB6612FNG's **15 V VM limit** ruled it out once I learned the reference product runs at **24 V**. That's why the final design uses the 40 V-rated **DRV8874** (see [section 03](../03_Component_Selection_and_BOM/README.md)).

## Files in this folder

| Path | Description |
|---|---|
| `MVP_PROJECT_GUIDE_Wall_Climbing_Glass.pdf` | Inspiration concept guide (not my design) |
| `media/` | Early-stage photos (concept diagrams, Cura slice, bench motor test) and the compressed breadboard test video |
| `mvp_stl/` | MVP duct/base STLs (plain and ribbed) |
| `early_schematics/` | V1/V2 KiCad schematics (`.kicad_sch`) with SVG/PNG renders |
| `25GA-370_test_motor/` | Test motor STEP/STL/photo/datasheet |

