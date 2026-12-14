# 02 — Reverse Engineering: Chovery CL-1

[← 01 Inspiration](../01_Inspiration_and_Early_Prototype/README.md) · [Main README](../README.md) · Next: [03 — Component Selection →](../03_Component_Selection_and_BOM/README.md)

**Date:** May 11, 2026 · **Full RE document:** [`WCR_Phase1_Reverse_Engineering.md`](WCR_Phase1_Reverse_Engineering.md)

Rather than invent a WCR from scratch, I bought a working commercial unit, the **Chovery CL-1 (model MW20230509, batch date May 2023)**, and took it apart in five stages. I photographed every part on a cutting mat and measured it with digital calipers. The goal was a **field-proven reference spec**: every later design decision had to answer "what does the Chovery do?"

## Official specifications (from the manual)

| Parameter | Value | Parameter | Value |
|---|---|---|---|
| Body (L×W×H) | 295 × 148 × 130 mm | Weight | **950 g** |
| Adapter | **24 V DC / 3.75 A** (90 W) | Rated power | 80 W |
| Battery | Li-Po 14.8 V, 650 mAh, 9.62 Wh (**UPS only**) | Battery runtime | ~20 min per manual (~7–9 min est.) |
| Safety rope | 4.5 m, 150 kgf | Cleaning speed | 4 min/m² (cleans twice) |
| Max area | 6 m tall × 5 m wide | Certifications | FCC, CE, RoHS |

---

## Stage 1 — Manual, accessories, cleaning ring

<table><tr>
<td><img src="photos/01_manual_and_accessories/IMG_4851.jpg" width="200"><br><sub>Spec page</sub></td>
<td><img src="photos/01_manual_and_accessories/IMG_4853.jpg" width="200"><br><sub>Remote functions and auto modes</sub></td>
<td><img src="photos/01_manual_and_accessories/IMG_4855.jpg" width="200"><br><sub>LED/error indication table</sub></td>
<td><img src="photos/01_manual_and_accessories/IMG_4856.jpg" width="200"><br><sub>IR remote</sub></td>
</tr><tr>
<td><img src="photos/01_manual_and_accessories/IMG_4857.jpg" width="200"><br><sub>Microfiber cloth (~130 mm)</sub></td>
<td><img src="photos/01_manual_and_accessories/IMG_4858.jpg" width="200"><br><sub>Cleaning ring, ~155 OD / ~115 ID mm</sub></td>
<td><img src="photos/01_manual_and_accessories/IMG_4861.jpg" width="200"><br><sub>Ring profile, snap latches</sub></td>
<td><img src="photos/01_manual_and_accessories/IMG_4854.jpg" width="200"><br><sub>Power/DC extension and ring fitting</sub></td>
</tr></table>

**Behavior I extracted from the manual:**
- **3 auto modes** (up→down strips, left sweep→down, right sweep→down) plus manual ▲▼◄► and Start/Stop over an **IR remote**. The remote works from the front and back of the glass.
- **LED status table:** orange = charging, green = charged, red flashing + beep = no power, red + blue + error code = hardware fault, and single red + beep for *friction check error*, *vacuum pressure too low*, and *air leakage*. That last group means the original **monitors vacuum pressure**.

## Stage 2 — Initial open and bottom-face measurements

<table><tr>
<td><img src="photos/02_initial_open/IMG_4862.jpg" width="200"><br><sub>Top shell</sub></td>
<td><img src="photos/02_initial_open/IMG_4864.jpg" width="200"><br><sub>Bottom: twin pad drives</sub></td>
<td><img src="photos/02_initial_open/IMG_4865.jpg" width="200"><br><sub>Width across pads, 136.8 mm</sub></td>
<td><img src="photos/02_initial_open/IMG_4866.jpg" width="200"><br><sub>Inner chassis width, 103.3 mm</sub></td>
</tr><tr>
<td><img src="photos/02_initial_open/IMG_4867.jpg" width="200"><br><sub>Pad-zone length</sub></td>
<td><img src="photos/02_initial_open/IMG_4868.jpg" width="200"><br><sub>Pad opening Ø 108.8 mm</sub></td>
<td><img src="photos/02_initial_open/IMG_4869.jpg" width="200"><br><sub>Pad-to-pad spacing, 145 mm</sub></td>
<td><img src="photos/02_initial_open/IMG_4871.jpg" width="200"><br><sub>Shell off: PCB, blower, drives</sub></td>
</tr></table>

| Dimension | Value | Method |
|---|---|---|
| Width across both pad openings | 136.8 mm | Caliper |
| Inner chassis width | 103.3 mm | Caliper |
| Pad-zone length | 145.86 mm | Caliper |
| Pad center-to-center | 145 mm | Caliper |
| Single pad opening | Ø 108.8 mm | Caliper |
| Edge sensors | 3 (top-center of bottom face) | Visual |

## Stage 3 — Housing, main PCB, DC jack, battery

<table><tr>
<td><img src="photos/03_housing_pcb_battery/IMG_4872.jpg" width="200"><br><sub>Main PCB HD-MST-V2.3</sub></td>
<td><img src="photos/03_housing_pcb_battery/IMG_4874.jpg" width="200"><br><sub>Motor sub-PCB with Hall sensor</sub></td>
<td><img src="photos/03_housing_pcb_battery/IMG_4875.jpg" width="200"><br><sub>DC-jack sub-PCB in top shell</sub></td>
<td><img src="photos/03_housing_pcb_battery/IMG_4879.jpg" width="200"><br><sub>Internal layout</sub></td>
</tr><tr>
<td><img src="photos/03_housing_pcb_battery/IMG_4884.jpg" width="200"><br><sub>ZONYOU 243040 14.8 V 650 mAh</sub></td>
<td><img src="photos/03_housing_pcb_battery/IMG_4885.jpg" width="200"><br><sub>Volute flange 83.05 mm</sub></td>
<td><img src="photos/03_housing_pcb_battery/IMG_4887.jpg" width="200"><br><sub>Blower assembly height check</sub></td>
<td><img src="photos/03_housing_pcb_battery/IMG_4888.jpg" width="200"><br><sub>Lower chassis stripped</sub></td>
</tr></table>

**Main PCB, HD-MST-V2.3:**
- ≥ 6 white JST-XH connectors and an FFC ribbon to the sensor/display board
- **35 V 100 µF** bulk caps on the 24 V bus (1.46× derating) and 3× **16 V 470 µF** on the logic rail
- SOT-23 / SO-8 packages for gate drivers and motor FETs
- **~40 components total.** This count became the complexity guardrail for my own board ([section 09](../09_AI_Workflow_Claude_Code_and_Audits/README.md)).

**Power architecture:** a 24 V adapter is the *primary* supply. The 4S LiPo (650 mAh, 3-wire with a thermistor/BMS lead) is a **UPS**, so the robot doesn't drop off the window if mains power is lost. I copied this architecture directly.

**Power budget I estimated:**

| Load | Typical | Peak |
|---|---|---|
| Vacuum motor | 40–50 W | ~60 W startup |
| Drive motor ×2 | 5–10 W each | ~15 W stall each |
| Logic | ~2 W | ~3 W |
| **Total** | **52–72 W** | **~93 W**, so the stock 90 W adapter is marginal and the redesign targets ≥ 100 W |

## Stage 4 — Vacuum assembly (volute, impeller, motor)

<table><tr>
<td><img src="photos/04_vacuum_assembly/IMG_4889.jpg" width="200"><br><sub>Blower assembly removed</sub></td>
<td><img src="photos/04_vacuum_assembly/IMG_4893.jpg" width="200"><br><sub>Inlet bore Ø 50.97 mm</sub></td>
<td><img src="photos/04_vacuum_assembly/IMG_4894.jpg" width="200"><br><sub>Flange OD 83.04 mm</sub></td>
<td><img src="photos/04_vacuum_assembly/IMG_4895.jpg" width="200"><br><sub>Housing height ~15.5 mm</sub></td>
</tr><tr>
<td><img src="photos/04_vacuum_assembly/IMG_4900.jpg" width="200"><br><sub>Al impeller OD 70.80 mm</sub></td>
<td><img src="photos/04_vacuum_assembly/IMG_4901.jpg" width="200"><br><sub>Blade height 10.37 mm</sub></td>
<td><img src="photos/04_vacuum_assembly/IMG_4902.jpg" width="200"><br><sub>Eye (hub) Ø 28.51 mm</sub></td>
<td><img src="photos/04_vacuum_assembly/IMG_4907.jpg" width="200"><br><sub>Vacuum motor can measurement</sub></td>
</tr></table>

| Part | Measurement | Engineering note |
|---|---|---|
| Volute flange OD | 83.04 mm | 6 mounting tabs, rubber O-ring seal in a flange groove |
| Inlet bore | 50.97 mm | Became my min. inlet requirement (≥ 51 mm) |
| Impeller OD / eye / blade height | 70.80 / 28.51 / 10.37 mm | **CNC-machined aluminum, backward-inclined**, ~7–8 blades, press-fit to the shaft |
| Vacuum motor | Ø 37.54 mm (per RE doc) pancake brushed DC, 24 V, direct drive | 2-wire JST |

**Key insight:** backward-curved blades are **non-overloading**. Power draw stays bounded even when the inlet is restricted (dirty cloth, partial seal), so suction can't stall the motor when glass impedance changes. The machined impeller wasn't practical to copy, so I chose an **off-the-shelf 24 V centrifugal blower** (WS7040) instead.

Airflow path: `glass gap → pad A + pad B openings → split internal duct → centrifugal volute → top exhaust vents`

## Stage 5 — Drivetrain

<table><tr>
<td><img src="photos/05_drivetrain/IMG_4909.jpg" width="200"><br><sub>Both drive motors in place</sub></td>
<td><img src="photos/05_drivetrain/IMG_4910.jpg" width="200"><br><sub>Worm → ~30T spur gear</sub></td>
<td><img src="photos/05_drivetrain/IMG_4913.jpg" width="200"><br><sub>RK-3042SAPC-25170, DC 24 V</sub></td>
<td><img src="photos/05_drivetrain/IMG_4914.jpg" width="200"><br><sub>Hall board MST-电机板-V2.5</sub></td>
</tr></table>

| Stage | Detail |
|---|---|
| Motor | **RK-3042SAPC-25170**, 24 V, ~30 mm can (RS-380 class), date code 230505 |
| Stage 1 | Integral brass **multi-start worm** → white plastic spur gear (~30 T) |
| Stage 2 | Spur → **internal ring gear** on the rotating pad assembly (perimeter drive, not center shaft) |
| Feedback | Hall-effect sensor on the motor sub-PCB ("MST motor board, no-water-spray side, V2.5") |
| Backdrive | The worm is **self-locking**, so the pads hold position with power off |

The worm mesh needs very tight tolerances and heavy grease, so I decided **not** to copy it with FDM. The redesign uses an off-the-shelf **self-locking worm-gear motor with a built-in Hall encoder** (JGY370 150:1).

---

## Inferred system architecture

```
24 V / 3.75 A adapter ──┐                     ┌─► Vacuum motor (Ø37.5 mm brushed, 24 V)
14.8 V 650 mAh UPS ─────┴─► HD-MST-V2.3 PCB ──┼─► Drive motor A (RK-3042SAPC + Hall)
                                              └─► Drive motor B (RK-3042SAPC + Hall)
Inputs: 3× IR edge sensors · IR remote receiver · 2× Hall encoders · (implied) vacuum pressure sense
Outputs: 4-color LED status · piezo buzzer
```

## Requirements this teardown produced

| Area | Requirement |
|---|---|
| Bus | 24 V primary; 4S Li-ion UPS; adapter ≥ 100 W |
| Suction | OTS 24 V centrifugal blower, ≥ 51 mm inlet, ≤ 85 mm OD, > 500–700 Pa static |
| Drive | 24 V self-locking worm motor with Hall encoder, one per pad |
| PCB | Dual 24 V H-bridge ≥ 2 A/ch, 2× encoder in, 3× IR in, IR remote, 24→5→3.3 V, 4S charger, ≤ ~80 × 60 mm, **~40 parts** |
| Chassis | FDM PETG/ASA, sealed suction ducting, 150 kgf safety-rope anchor |

## Files

- [`WCR_Phase1_Reverse_Engineering.md`](WCR_Phase1_Reverse_Engineering.md): the full original RE document (all tables, open items)
- [`photos/`](photos/): 52 teardown photos (downscaled to 1400 px) in 5 stage folders
