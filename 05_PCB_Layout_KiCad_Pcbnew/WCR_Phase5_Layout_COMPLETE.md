# WCR V1 — Phase 5 Layout
## PCB Layout Complete — Deliverable Record

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 5 — PCB Layout in KiCad
**Status:** 🟢 LAYOUT COMPLETE — DRC passed, Gerbers ready for JLCPCB
**Date Completed:** June 2026
**KiCad Version:** 9.0.6
**Board File:** `KICAD_WCR_FINAL_FILES_PCB_CREATION.kicad_pcb`

---

# PHASE 5 DELIVERABLE SUMMARY

| Deliverable | Status | File |
|---|---|---|
| KiCad PCB file | ✅ Complete | `KICAD_WCR_FINAL_FILES_PCB_CREATION.kicad_pcb` |
| Gerber package | ✅ Ready for upload | `WCR_V1_Gerbers.zip` |
| DRC report | ✅ 0 unconnected, 20 suppressed | `DRC_PHASE_5.rpt` |
| Phase 5 layout PDF | ✅ Export from KiCad | `WCR_Phase5_Layout.pdf` |
| IR sensor breakout boards | ✅ Two variants ready | `WCR_IR_Sensor_Breakout_1st_VARIATION.kicad_pcb` / `_2nd_Variation.kicad_pcb` |

---

# BOARD SPECIFICATIONS (LOCKED)

| Parameter | Value |
|---|---|
| Board dimensions | **70.5 × 85.0 mm** |
| Layer count | **4** |
| Stackup | F.Cu / In1.Cu (GND) / In2.Cu (+24V) / B.Cu |
| Copper weight | 1oz outer, 0.5oz inner |
| Board thickness | 1.6mm |
| Surface finish | ENIG (recommended) or HASL |
| Min trace width | 0.25mm (signal) |
| Min via drill | 0.3mm |
| Min annular ring | 0.05mm |
| Component count (on-board) | 108 of 114 (6 intentionally off-board — IR sensor breakouts) |
| Total nets | 96 |
| Total vias | 118 |

---

# STACKUP DEFINITION

| Layer | Net Assignment | Function |
|---|---|---|
| F.Cu | Signal + power trunks + GND pour | Component side, primary routing |
| In1.Cu | GND (full board pour) | Return current plane, signal shielding |
| In2.Cu | +24V (full board pour) | Power distribution to switching ICs |
| B.Cu | GND pour + overflow routing | Stitching, crossover traces |

**All four layers have solid copper pours filled and stitched.**

---

# NET CLASS DEFINITIONS

| Net Class | Min Width | Clearance | Assigned Nets |
|---|---|---|---|
| Power_HV | 0.8mm | 0.3mm | +24V, +24V_RAW, PH_NODE, SW_NODE, Motor outputs |
| Power_LV | 0.4mm | 0.2mm | +5V, +3.3V, BAT_OUT_NODE |
| Default | 0.25mm | 0.15mm | All signal nets |

---

# VIA DEFINITIONS

| Type | Pad Dia | Drill | Count | Used For |
|---|---|---|---|---|
| Signal via | 0.6mm | 0.3mm | 61 | Signal routing, GND stitching |
| Power via | 0.8mm | 0.4mm | 57 | Power plane connections, thermal pads |

**All vias are standard through-hole. No blind or buried vias.**

---

# PLACEMENT SUMMARY

## Zone Partitioning

| Zone | Components | Location |
|---|---|---|
| NOISY | U3 TPS54331, U5 CN3704, U7/U8 DRV8874, L1, L_CHG1, Q1, F1, D1 | Top-right quadrant |
| QUIET | U9 TSOP38238, J15/J16/J17 sensor connectors, pull resistors | Left edge |
| NEUTRAL | U1 ESP32-S3, U4 AMS1117, U6 74LVC2T45, J9 USB-C, SW1/SW2 | Bottom-center |

## Critical Placement Distances (Verified)

| Pair | Distance | Status |
|---|---|---|
| U3 ← C_IN_BUCK (hot loop) | 5.7mm centroid (~1.7mm edge) | ✅ Acceptable — physical limit |
| U3 ← L1 (SW node) | 9.3mm centroid | ✅ Acceptable |
| U3 ← C_BOOT1 | 3.5mm centroid | ✅ Ideal |
| U3 ← D2 SS34 catch diode | 7.8mm centroid | ✅ Acceptable |
| U7 ← C_21 VM bulk (post-fix) | 3.35mm centroid | ✅ Acceptable |
| U7 ← C_20 VM bypass (post-fix) | 2.55mm centroid | ✅ Ideal |
| U8 ← C_25 VM bulk | 6.2mm centroid | ✅ Acceptable |
| U5 ← L_CHG1 | 14.7mm centroid | ✅ Acceptable |
| U1 ESP32 ← all noisy ICs | >46mm minimum | ✅ Excellent separation |

## Antenna Keepout

- Zone name: `ESP_ANTENNA_AREA`
- Layers blocked: **F.Cu, In1.Cu, In2.Cu, B.Cu** (all 4 copper layers)
- Dimensions: 6.0 × 18.0 mm at the antenna end of U1
- Extends to board edge: ✅

---

# COPPER POUR VERIFICATION

| Layer | Net | Status |
|---|---|---|
| F.Cu | GND | ✅ Filled |
| In1.Cu | GND | ✅ Filled |
| In2.Cu | +24V | ✅ Filled |
| B.Cu | GND | ✅ Filled |

GND stitching vias placed across open areas connecting F.Cu → In1.Cu → B.Cu GND pours into a single reference plane.

---

# THREE-TIER AUDIT RESULTS

## Tier 1 — Netlist vs PCB Consistency

| Check | Result |
|---|---|
| Component count | Netlist 114, PCB 108 — delta = 6 off-board IR sensors ✅ |
| Value mismatches | 0 ✅ |
| Extra components in PCB | 0 ✅ |
| All netlist components accounted for | ✅ |

**Verdict: PASS**

## Tier 2 — Electrical Integrity

| Check | Result | Notes |
|---|---|---|
| Board outline | 70.5 × 85mm ✅ | Within JLCPCB 100×100mm cheap tier |
| All 4 copper pours filled | ✅ | |
| Antenna keepout all 4 layers | ✅ | |
| Via audit — zero bad vias | ✅ | 118 total |
| 24V trace widths | ✅ | 0.8mm on trunk, narrowed only at IC pad entries by physical constraint |
| Motor trace widths | ✅ | 0.4mm — IC pad constraint acknowledged, acceptable at operating current |
| GND trace widths | ✅ | 0.8mm stubs to vias |
| Noisy ↔ quiet separation | ✅ | All pairs >20mm, minimum 22.7mm (U7↔U9) |
| Thermal decap distances | ✅ | All within acceptable range post-fix |

**Accepted trace width deviations:**
- +24V entry stubs to IC pads: 0.4mm where 0.8mm physically impossible. Short stubs (<2mm). Thermal impact negligible.
- Motor output traces (MOTORA/B P/N): 0.4mm — IC pad geometry constraint. Acceptable at continuous operating current (~0.5A). Stall current (1.8A) brief.

**Verdict: PASS with accepted deviations**

## Tier 3 — Functional Block Verification

| Functional Block | Status | Components Verified |
|---|---|---|
| 24V Input Protection | ✅ | J8, F1, Q1, D1, C_BULK_24V1, C_BYPASS_24V1 |
| 5V Buck (TPS54331) | ✅ | U3, L1, D2, C_IN_BUCK, C_OUT_BUCK_1/2, C_BOOT1, C_SS1, C_COMP1/2, R_COMP1, R_FB1/2 |
| 3.3V LDO (AMS1117) | ✅ | U4, C_IN_LDO1, C_OUT_LDO_1 |
| Battery Charger (CN3704) | ✅ | U5, L_CHG1, D_CHG_CAT1, Q_CHG1, C_VG1, C_IN_CHG1, C_OUT_CHG1, R_SNS1, R_NTC_BIAS1, R_BLEED_CHG1 |
| Motor Driver A (DRV8874) | ✅ | U7, C_21, C_20, C_23, C_CP_A1 |
| Motor Driver B (DRV8874) | ✅ | U8, C_25, C_27, C_28, C_CP_B1 |
| ESP32-S3 MCU | ✅ | U1, C_ESP_BULK1/BYPS1, C_EN1, R_BOOT1, R_STRAP1, R_EN1, SW1, SW2 |
| Level Shifter | ✅ | U6, C_74LVC_A1/B1 |
| USB-C | ✅ | J9, R_CC1, R_CC2 |
| Blower MOSFET | ✅ | Q2, R_GATE_PD1, J12 |
| IR Remote Receiver | ✅ | U9, R_1 |
| Buzzer | ✅ | BZPIEZO1 (TMB12A05), R_23 |
| Motor Connectors | ✅ | J10, J11 |
| IR Sensor Connectors | ✅ | J15, J16, J17 |
| Battery Connector | ✅ | J7 |
| Encoder Connector | ✅ | J13 |
| Status LEDs | ✅ | LED_1 through LED_6 |
| OR-ing Diode | ✅ | D_ORING1 |

All 18 functional blocks complete. **Verdict: PASS**

---

# FINAL DRC STATUS

**0 unconnected pads — confirmed.**

| Error Type | Count | Disposition |
|---|---|---|
| starved_thermal (U3/U7 sub-pads) | 5 | **Suppressed** — thermal connection exists (1 spoke). JLCPCB manufactures fine. |
| hole_clearance (J9 USB-C NPTH) | 4 | **Suppressed** — inherent to XKB USB-C footprint geometry. Industry-standard connector. |
| shorting_items (J9 VBUS NC pads) | 2 | **Suppressed** — adjacent NC VBUS pads, not a real short. USB-C connector geometry. |
| solder_mask_bridge (J9 VBUS) | 2 | **Suppressed** — same J9 VBUS pads. Not a routing error. |
| malformed_courtyard (U7/U8) | 4 | **Suppressed** — custom DRV8874 footprint cosmetic issue. Does not affect Gerbers. |
| lib_footprint_mismatch (U1) | 1 | **Suppressed** — ESP32 footprint intentionally modified for antenna keepout. |
| text_height (D1) | 1 | **Suppressed** — 0.7874mm vs 0.8mm, 0.0126mm cosmetic deviation. |
| **TOTAL SUPPRESSED** | **20** | All footprint-internal or connector-inherent |
| **ROUTING ERRORS** | **0** | |
| **UNCONNECTED PADS** | **0** | |

---

# IR SENSOR BREAKOUT BOARDS

Two variants designed for chassis mounting flexibility.

| Parameter | Variant A | Variant B |
|---|---|---|
| Board size | 12 × 16 mm | 11 × 15.5 mm |
| Components | J2 (JST 3-pin), OPT2 (TCRT5000L), R_4 (1k) | J2 (JST 3-pin), OPT2 (TCRT5000L), R_4 (1k) |
| JST orientation | Top (sensor bottom) | Bottom (sensor top — for wall-constrained mounts) |
| Routed | ✅ 14 segments | ✅ 16 segments |
| GND pour | Not added — optional at <20mA | Not added — optional |

**Connection to main board:** Each sensor connects via 3-pin XH JST to J15/J16/J17.

| Pin | Signal | Source |
|---|---|---|
| 1 | +5V (via LED series resistor 1k on breakout) | Main board +5V rail |
| 2 | GND | Main board GND |
| 3 | IR_SENS_X (phototransistor collector, pulled to +3.3V on main board) | Main board R_24/25/26 → ESP32 ADC |

**Critical note:** Pull-up resistors R_24/25/26 are on the MAIN BOARD pulled to +3.3V — not 5V. This protects ESP32-S3 ADC inputs from 5V overvoltage.

---

# GERBER PACKAGE — JLCPCB UPLOAD SPECIFICATION

## Layers to export (File → Plot → Gerber):

| Layer | File | Required |
|---|---|---|
| F.Cu | `*.gtl` | ✅ |
| B.Cu | `*.gbl` | ✅ |
| In1.Cu | `*.g2l` | ✅ |
| In2.Cu | `*.g3l` | ✅ |
| F.Mask | `*.gts` | ✅ |
| B.Mask | `*.gbs` | ✅ |
| F.Silkscreen | `*.gto` | ✅ |
| B.Silkscreen | `*.gbo` | ✅ |
| F.Paste | `*.gtp` | ✅ (for PCBA) |
| Edge.Cuts | `*.gko` | ✅ |
| Drill file | `*.drl` | ✅ |

## JLCPCB Order Parameters:

| Parameter | Value |
|---|---|
| Layers | 4 |
| Dimensions | 70.5 × 85mm |
| PCB Qty | 5 |
| PCB Thickness | 1.6mm |
| PCB Color | Green (or preference) |
| Surface Finish | ENIG |
| Copper Weight (outer) | 1oz |
| Copper Weight (inner) | 0.5oz |
| Min Hole Size | 0.3mm |
| Min Line Width | 0.25mm |
| Via Covering | Tented |
| Assembly | PCBA (for SMD components with LCSC C-numbers) |

---

# PHASE 5 COMPLETION CHECKLIST

- [x] Board outline set — 70.5 × 85mm
- [x] 4-layer stackup configured in Board Setup
- [x] Net classes entered (Power_HV, Power_LV, Default)
- [x] All 114 components placed (108 on-board, 6 off-board by design)
- [x] Zone partitioning — noisy/quiet/neutral
- [x] Antenna keepout — all 4 copper layers
- [x] 24V input chain routed (J8 → F1 → Q1 → D1 → bulk caps)
- [x] Buck converter routed (TPS54331 + hot loop)
- [x] LDO routed (AMS1117)
- [x] Battery charger routed (CN3704 + L_CHG1 + pass FET)
- [x] Motor driver routing (U7/U8 with decap clusters)
- [x] Motor output traces to J10/J11
- [x] 5V trunk trace (L1 output → branches to all 5V loads)
- [x] 3.3V trunk trace (U4 output → branches to all 3.3V loads)
- [x] Signal routing (PWM, DIR, nSLEEP, FAULT, encoder, ADC, IR, LED, USB, buzzer)
- [x] USB-C D+/D- routed with B.Cu crossover
- [x] GND pour — F.Cu
- [x] GND pour — In1.Cu
- [x] +24V pour — In2.Cu
- [x] GND pour — B.Cu
- [x] GND stitching vias placed
- [x] Thermal vias under U3/U7/U8 exposed pads assigned to GND
- [x] Via sizes corrected (0.6/0.3 signal, 0.8/0.4 power)
- [x] DRC — 0 unconnected pads
- [x] DRC — 20 suppressed (all footprint-internal or connector-inherent)
- [x] 3-tier audit — all tiers PASS
- [x] Gerbers generated
- [ ] JLCPCB order placed (Phase 6)

---

# NEXT PHASE

**Phase 6 — Fabrication & Assembly Order (JLCPCB)**

1. Upload Gerber ZIP to JLCPCB
2. Order 5× PCBs with PCBA for SMD components
3. Upload BOM CSV (LCSC C-numbers) and CPL (pick-and-place centroid file)
4. Hand-solder extended parts and THT components after receipt:
   - J8 barrel jack
   - C_BULK_24V1 (100uF electrolytic)
   - BZPIEZO1 (TMB12A05 buzzer)
   - U9 TSOP38238
   - All JST connectors
5. Confirm assembled samples before powering up (Phase 8 bring-up)

**Estimated cost:** ~$150-200 for 5 assembled boards

---

*Document generated at end of Phase 5 layout session.*
*KiCad PCB file is the ground truth. This document is a record, not a substitute.*
