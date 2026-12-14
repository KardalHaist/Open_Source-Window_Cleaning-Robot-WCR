# Open-Source Window Cleaning Robot
## Reverse Engineering Documentation — Chovery CL-1

**Reference Unit:** Chovery CL-1 (Model MW20230509)  
**Project Goal:** Open-source, 3D-printable, custom-PCB window cleaning robot  
**Author:** Florida Tech EE Student  
**Status:** 🟡 Reverse Engineering Complete — Design Phase Next  
**Last Updated:** Batch 5 (Final RE Batch)

---

## Table of Contents

1. [Official Product Specifications](#1-official-product-specifications)
2. [Chassis & Mechanical Dimensions](#2-chassis--mechanical-dimensions)
3. [Cleaning System — Pads, Ring & Cloth](#3-cleaning-system--pads-ring--cloth)
4. [Vacuum Motor Assembly](#4-vacuum-motor-assembly)
5. [Drive Motor Assembly](#5-drive-motor-assembly)
6. [Electrical System](#6-electrical-system)
7. [PCB Analysis](#7-pcb-analysis)
8. [Sensor & Indicator System](#8-sensor--indicator-system)
9. [Control System](#9-control-system)
10. [System Architecture Summary](#10-system-architecture-summary)
11. [Design Decisions for Redesign](#11-design-decisions-for-redesign)
12. [Open Items / TBD](#12-open-items--tbd)

---

## 1. Official Product Specifications

| Parameter | Value |
|---|---|
| Model | CHOVERY-CL.1 |
| Serial / Batch | MW20230509 |
| Body Dimensions (L×W×H) | 295 × 148 × 130 mm |
| Weight | 950 g |
| AC Input | 100–240 VAC, 50–60 Hz |
| Adapter Output | **24V DC / 3.75A** |
| Rated Power Consumption | 80W |
| AC Cord Length | 1.0 m |
| DC Extension Cord Length | 4.0 m |
| Safety Rope Length | 4.5 m (rated 150 kgf tensile) |
| Battery Chemistry | Li-Po |
| Battery Voltage | 14.8V nominal |
| Battery Capacity | 650 mAh / 9.62 Wh |
| Battery Runtime | ~7–9 min (UPS backup only) |
| Cleaning Speed | 4 min/m² (area cleaned twice) |
| Max Cleaning Area | 6 m height × 5 m width |
| Certifications | FCC, CE, RoHS |
| Manufacturer | Chovery Technology Inc. — Made in China |

---

## 2. Chassis & Mechanical Dimensions

### 2.1 Overall Chassis

| Dimension | Value | Source |
|---|---|---|
| Overall length | 295 mm | Manual |
| Overall width | 148 mm | Manual |
| Overall height | 130 mm | Manual |
| Form factor | Stadium / pill shape | Visual |
| Upper shell material | White ABS | Visual |
| Lower chassis material | Black ABS | Visual |
| Shell separation | Screw-retained perimeter | Visual |

### 2.2 Bottom Face — Pad Zone

| Dimension | Value | Method |
|---|---|---|
| Total width across both pad openings | 136.8 mm | Caliper |
| Inner chassis width | 103.3 mm | Caliper |
| Pad zone length (long axis) | 145.86 mm | Caliper |
| Pad-to-pad center spacing | 145 mm | Caliper |
| Single pad opening diameter | 108.8 mm | Caliper |
| Edge/cliff sensor count | 3 | Visual |
| Sensor array location | Top-center of bottom face | Visual |
| Safety rope anchor | Bottom-center of chassis | Visual |

### 2.3 Internal Layout (Top-Down, Stripped)

```
┌─────────────────────────────────────────┐
│  [SENSORS]   [DC JACK SUB-PCB]          │  ← Top edge
│                                         │
│  [MAIN PCB]  [VACUUM ASSEMBLY]  [BATT]  │  ← Center zone
│                                         │
│  [DRIVE A]                   [DRIVE B]  │  ← End caps
└─────────────────────────────────────────┘
```

---

## 3. Cleaning System — Pads, Ring & Cloth

### 3.1 Cleaning Ring (ABS Retainer)

| Dimension | Value | Method |
|---|---|---|
| Outer diameter | ~155 mm | Mat scale estimate |
| Inner diameter | ~115 mm | Mat scale estimate |
| Ring face width | ~20 mm | Mat scale estimate |
| Latch tab count | 18 | Visual count |
| Material | Rigid black ABS | Visual |
| Attachment to drive ring | 6-point snap latch | Visual |

### 3.2 Cleaning Cloth

| Parameter | Value |
|---|---|
| Shape | Circular disc |
| Diameter | ~130 mm |
| Material | Microfiber lint-free |
| Qty supplied | 10× |
| Mounting | Stretched over cleaning ring, retained by snap tabs |

### 3.3 Pad Drive Ring / Rotating Assembly

| Feature | Detail |
|---|---|
| Drive method | Ring-gear perimeter (not center shaft) |
| Motor interface | Blue motor/encoder housing at ring perimeter |
| Cloth retention | Cleaning ring snaps onto rotating disc — 6 latches |

---

## 4. Vacuum Motor Assembly

> ⚠️ **Design Decision:** Original uses custom CNC-machined aluminum impeller.  
> Replication is not cost-effective. Use off-the-shelf 24V centrifugal blower. See §11.2.

### 4.1 Volute Housing

| Dimension | Value | Method |
|---|---|---|
| Outer flange diameter | 83.04 mm | Caliper |
| Inlet bore diameter | 50.97 mm | Caliper |
| Total housing height | 15.5 mm | Caliper |
| Wall thickness | 10.78 mm | Caliper |
| Mounting tabs | 6× evenly spaced | Visual |
| Seal method | Rubber O-ring in flange groove | Visual |
| Material | Black ABS | Visual |

### 4.2 Impeller

| Dimension | Value | Method |
|---|---|---|
| Outer diameter | 70.80 mm | Caliper |
| Eye (hub) diameter | 28.51 mm | Caliper |
| Blade height | 10.37 mm | Caliper |
| Material | Machined aluminum | Visual/tactile |
| Blade geometry | Backward-inclined centrifugal | Visual |
| Blade count | ~7–8 | Visual |
| Shaft attachment | Direct press-fit to motor shaft | Visual |

**Engineering note:** Backward-curved blades are non-overloading. Power draw is bounded even under inlet restriction (dirty cloth, partial seal). This is deliberate — suction motor cannot destabilize adhesion under variable glass impedance.

### 4.3 Vacuum DC Motor

| Parameter | Value | Method |
|---|---|---|
| Can diameter | 37.54 mm | Caliper |
| Form factor | Pancake / flat brushed DC | Visual |
| Voltage | 24V | System bus |
| Connection | 2-wire red/black, 2-pin JST | Visual |
| Gearbox | None — direct shaft drive | Visual |

### 4.4 Assembly Stack (Bottom to Top)

```
[Glass surface]
      ↑
[Lower volute — ABS scroll + tongue geometry]
      ↑
[Aluminum impeller — backward-curved, press-fit to shaft]
      ↑
[Upper volute cover — aluminum disc shroud]
      ↑
[Brushed DC motor — 37.54mm can, direct drive]
```

---

## 5. Drive Motor Assembly

### 5.1 Drive Motor — Confirmed Specs

| Parameter | Value | Source |
|---|---|---|
| Part number | **RK-3042SAPC-25170** | Can label |
| Voltage | **DC 24V** | Can label |
| Date code | 230505 (May 2023) | Can label |
| Can diameter | ~30 mm | Visual estimate |
| Motor class | RS-300 / RS-380 equivalent | Visual |
| Output shaft | Integral brass worm gear | Visual |
| Worm starts | ~6–7 (multi-start) | Visual |
| Quantity | 2× (one per pad) | Visual |

### 5.2 Motor Sub-PCB

| Parameter | Value |
|---|---|
| Board marking | MST-电机板-不喷水面-V2.5 |
| Translation | "MST Motor Board, No Water Spray Surface, V2.5" |
| Feedback sensor | Hall effect — encoder feedback confirmed |
| Connector | JST bottom-mount |
| Polarity | +/− marked |

### 5.3 Original Drive Mechanism

| Stage | Detail |
|---|---|
| Stage 1 | Motor worm → large white plastic spur gear (~30 tooth) |
| Stage 2 | Spur gear → internal ring gear on rotating pad assembly |
| Lubrication | Heavy grease packing |
| Backdrive prevention | Inherent — worm gear self-locking |
| Tolerance requirement | Extremely tight — worm mesh precision critical |

> ⚠️ **Design Decision:** Original mechanism will NOT be replicated.  
> Too tight-tolerance for 3D print reliability.  
> Redesign: TBD — worm gear motor + press-fit sealed bearing + D-shaft crossarm coupling.  
> Full mechanism to be detailed in mechanical design session.

---

## 6. Electrical System

### 6.1 Power Architecture

| Rail | Source | Consumers | Notes |
|---|---|---|---|
| 24V DC (primary) | Wall adapter 24V/3.75A | Vacuum motor, drive motors, PCB | Continuous operation |
| 14.8V (UPS) | ZONYOU 243040 LiPo | Full system on power loss | Backup only |
| Logic (TBD) | Buck converter on PCB | MCU, sensors, drivers | Stepped down from 24V |

> ⚠️ Battery is UPS only. Robot requires 24V adapter for primary operation.  
> ~7–9 min battery runtime is acceptable for redesign purposes.

### 6.2 UPS Battery — Confirmed Specs

| Parameter | Value |
|---|---|
| Manufacturer | ZONYOU |
| Part number | 243040 |
| Voltage | 14.8V nominal |
| Capacity | 650 mAh |
| Energy | 9.62 Wh |
| Wire count | 3 — red (+), black (−), white (thermistor/BMS) |
| Form factor | Soft-pouch LiPo |
| Est. dimensions | ~40 × 30 × 24 mm |
| Date code | 230424 (April 2024) |

### 6.3 Power Budget

| Component | Typical | Peak |
|---|---|---|
| Vacuum motor | ~40–50W | ~60W startup |
| Drive motor A | ~5–10W | ~15W stall |
| Drive motor B | ~5–10W | ~15W stall |
| PCB + logic | ~2W | ~3W |
| **Total** | **~52–72W** | **~93W** |

> ⚠️ Original 90W adapter is tight at peak. Redesign target: ≥100W adapter.

---

## 7. PCB Analysis

### 7.1 Main PCB

| Parameter | Value |
|---|---|
| Board designation | HD-MST-V2.3 |
| Connector type | White JST-XH |
| JST count | ≥ 6 |
| Bulk capacitors | 35V 100µF — 24V bus, derated at 1.46× margin ✓ |
| Secondary caps | 16V 470µF × 3 — logic rail (likely 5V or 12V) |
| IC packages | SOT-23, SO-8 — gate drivers / motor FETs |
| Ribbon cable | FFC — likely to sensor/display sub-board |

### 7.2 DC Power Input Sub-PCB

| Feature | Detail |
|---|---|
| Connector | Standard barrel jack (24V input) |
| Mounting | 2-screw to upper shell interior |
| Board marking | L板-不喷水市 (conformal coating warning) |
| Wires | Red/black power + white charge detect signal |

### 7.3 Motor Sub-PCB (per drive motor)

| Feature | Detail |
|---|---|
| Board | MST-电机板-不喷水面-V2.5 |
| Function | Hall feedback + motor terminals |
| Sensor | Hall effect dome, center-mounted |
| Connector | JST bottom-mount |

---

## 8. Sensor & Indicator System

### 8.1 Edge / Cliff Detection

| Parameter | Value |
|---|---|
| Sensor type | IR (inferred) |
| Count | 3 |
| Location | Top-center of bottom face |
| Function | Auto-detect window edges, stop at boundary |

### 8.2 LED Indicator Table

| Situation | Indication |
|---|---|
| Battery charging | Orange LED ON |
| Battery full | Green LED ON |
| No power | Red LED flashing + beep |
| Hardware error | Red + Blue LED flashing + error number |
| Friction check error | Red LED × 1 + beep |
| Vacuum pressure too low | Red LED × 1 + beep |
| Air leakage detected | Red LED × 1 + beep |

---

## 9. Control System

### 9.1 Remote Control Functions

| Function | Button |
|---|---|
| Auto up→down | ▲⊙ |
| Auto left→down | ◄⊙ |
| Auto right→down | ⊙► |
| Manual up | ▲ |
| Manual down | ▼ |
| Manual right | ► |
| Manual left | ◄ |
| Stop | STOP |
| Start/Stop toggle | ►❙❙ |

### 9.2 Auto Cleaning Modes (3 total)

| Mode | Pattern |
|---|---|
| 1 | Vertical strips — up then down |
| 2 | Left sweep then down |
| 3 | Right sweep then down |

### 9.3 Communications

| Parameter | Value |
|---|---|
| Remote type | IR (inferred) |
| Coverage | Front and back of device |
| Protocol | Unknown — TBD |

---

## 10. System Architecture Summary

```
┌──────────────────────────────────────────────────────────┐
│                   CHOVERY CL-1 SYSTEM                    │
│                                                          │
│  POWER INPUT:                                            │
│  24V/3.75A Adapter ───────────────┐                      │
│  14.8V 650mAh LiPo (UPS) ─────────┤                      │
│                                   ▼                      │
│                           HD-MST-V2.3 PCB                │
│                                   │                      │
│  ACTUATORS:                       │                      │
│  Vacuum Motor (37.54mm brushed) ◄─┤  24V                 │
│  Drive Motor A (RK-3042SAPC)    ◄─┤  24V + Hall enc.     │
│  Drive Motor B (RK-3042SAPC)    ◄─┘  24V + Hall enc.     │
│                                                          │
│  SENSORS:                                                │
│  3× IR edge/cliff sensors                                │
│  Vacuum pressure sensor (implied)                        │
│  2× Hall encoders (one per drive motor)                  │
│                                                          │
│  COMMS:                                                  │
│  IR receiver                                             │
│  4-color LED status                                      │
│  Piezo buzzer                                            │
└──────────────────────────────────────────────────────────┘
```

### 10.2 Vacuum Airflow Path

```
[Glass surface gap]
        ↑ suction
[Pad A opening] ──┐
                   ├──→ [Internal split duct] ──→ [Centrifugal volute] ──→ [Top exhaust vents]
[Pad B opening] ──┘              ↑
                         single 37.54mm brushed DC motor
```

---

## 11. Design Decisions for Redesign

### 11.1 Power System

| Decision | Choice | Rationale |
|---|---|---|
| Primary bus voltage | 24V DC | Matches all motor specs |
| UPS battery | 14.8V LiPo ≥650mAh | Compatible, 7–9 min acceptable |
| Adapter rating | ≥100W | Original 90W is tight at peak |
| Battery connector | XT30 or JST-PH 3-pin | Replaces original custom connector |

### 11.2 Vacuum / Suction System

| Decision | Choice | Rationale |
|---|---|---|
| Blower type | Off-the-shelf 24V centrifugal blower | CNC aluminum impeller not replicable |
| Min inlet diameter | ≥51 mm | Match original volute inlet |
| Target impeller OD | ~70–75 mm | Match original performance |
| Max housing OD | ≤85 mm | Fit within chassis footprint |
| Min static pressure | >500 Pa | Estimated for 950g glass adhesion |
| Candidate family | JDC-series 24V micro centrifugal | Source: LCSC / Alibaba |

### 11.3 Drive System

| Decision | Choice | Rationale |
|---|---|---|
| Motor type | 24V worm gear DC motor | Backdrive prevention, torque multiplication |
| Drive coupling | TBD — sealed bearing + D-shaft crossarms | Simpler than original mechanism |
| Encoder feedback | Retain Hall effect | Required for closed-loop + slip detection |
| Full mechanism | TBD in mechanical design session | Partial design described, not finalized |

### 11.4 PCB Design Targets

| Parameter | Target |
|---|---|
| Microcontroller | TBD — WiFi/BT capable preferred |
| Motor drivers | Dual H-bridge, 24V rated, ≥2A/ch |
| Vacuum driver | High-side switch or full H-bridge |
| Encoder inputs | 2× Hall effect |
| Sensor inputs | 3× IR analog/digital |
| Communications | IR receiver + optional WiFi/BLE |
| Power regulation | 24V → 5V and 3.3V buck converters |
| Battery management | 4S LiPo charger + BMS IC |
| PCB footprint | ≤80 × 60 mm |

### 11.5 3D Printing Strategy

| Component | Approach |
|---|---|
| Main chassis | FDM — PETG or ASA (moisture/UV resistant) |
| Drive motor mounts | FDM — designed to chosen worm gear motor |
| Pad bearing race | TBD — may need resin for tolerance |
| Blower housing | Use OTS blower housing directly |
| Impeller | NOT 3D printed — use OTS blower unit |
| Upper shell / cover | FDM — cosmetic, PETG |

---

## 12. Open Items / TBD

| Item | Priority | Notes |
|---|---|---|
| Drive motor selection | HIGH | 24V worm gear, ~30mm can, Hall encoder |
| Blower selection | HIGH | 24V, >500Pa, ≤85mm OD |
| Full drive mechanism design | HIGH | Bearing + D-shaft interface geometry |
| MCU selection | HIGH | WiFi/BT preferred for app control |
| Motor driver IC | HIGH | 24V, ≥2A/ch |
| PCB schematic | HIGH | After component selection |
| Pad drive gear ratio | MEDIUM | Need RPM target for cleaning speed |
| Encoder firmware | MEDIUM | Closed-loop speed + slip detection |
| Edge sensor selection | MEDIUM | IR type, FOV, mounting |
| Safety rope anchor | MEDIUM | Must meet 150 kgf structural requirement |
| Pressure sensor | MEDIUM | Suction monitoring (original had this) |
| Battery charger circuit | MEDIUM | 4S LiPo BMS + charger IC |
| IR remote protocol | LOW | Or replace with BLE app |
| Chassis dimension finalization | LOW | After all components selected |
| Weight budget | LOW | Target ≤950g or lighter |
| Full BOM | LOW | After all components confirmed |

---

*End of Reverse Engineering Documentation — Chovery CL-1*  
*Next phase: Component selection + mechanical design + PCB schematic*
