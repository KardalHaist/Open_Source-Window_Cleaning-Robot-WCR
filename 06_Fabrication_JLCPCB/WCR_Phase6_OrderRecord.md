# WCR V1 — Phase 6 Fabrication & Assembly Order
## JLCPCB PCB/PCBA Order Record — Deliverable

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 6 — Fabrication & Assembly Order (JLCPCB)
**Status:** 🟡 ORDER CONFIGURED — pending final submission
**Date:** July 2026
**KiCad Version:** 9.0.6
**Board File (as submitted):** `KICAD_WCR_FINAL_FILES_PCB_CREATION_LAST_AUDIT.kicad_pcb` + spray-circuit addition (see below)

---

# 1. LATE-STAGE SCHEMATIC ADDITION — WATER SPRAYER CIRCUIT

Added same-session, pre-fab, full audit pass applied before submission.

## New components

| Ref | Part | LCSC | Notes |
|---|---|---|---|
| J_SPRAY1 | 2-pin JST-XH | — (hand-solder, off-board pump) | Off-board connector, pump not on PCB |
| Q_SPRAY1 | AO3400A | C20917 (reused, same as Q2) | Low-side switch |
| D_SPRAY1 | SS34 | C7420365 (reused, same as D2/D_CHG_CAT1) | Flyback diode |
| R_GATE_SPRAY | 220Ω, 0603 | **Not yet sourced** — new value, not in existing BOM pool | Gate series resistor |
| R_PD_SPRAY1 | 10kΩ, 0603 | C167144 (reused pool) | Gate pulldown, prevents floating-gate turn-on at boot |

## Topology

```
+5V ──────┬────────────────────────► J_SPRAY1 Pin 1  (pump +)
          │
     SS34 cathode
          │
     SS34 anode
          │
J_SPRAY1 Pin 2 ──┴───────────────────► Q_SPRAY1 Drain
(pump −)                                     │
                                       Q_SPRAY1 Source ── GND

GPIO9 ──[R_GATE_SPRAY, 220Ω]──► Q_SPRAY1 Gate
                                     │
                        [R_PD_SPRAY1, 10kΩ]── GND
```

## GPIO assignment

**GPIO9** — confirmed free per Sheet 2 audit (formerly I²C SCL, bus removed, explicitly NC'd). Not a strapping pin, not UART, not PSRAM-shared.

**Explicitly excluded:** GPIO35/36/37 — despite prior doc notes marking these NC "for no-PSRAM variant," the board uses **ESP32-S3-WROOM-1-N8R2**, which internally bonds these pins to PSRAM. Not available as GPIO on the part actually populated.

## Corrections made during this addition (caught before fab, not after)

- **D_SPRAY1 orientation** — initial schematic placement had cathode/anode reversed (anode on +5V, cathode on switched node). This creates a forward-biased short path (+5V → diode → FET R_DS(on) → GND) whenever Q_SPRAY1 turns on, calculated at ~94A fault current — far beyond both SS34 (3A) and AO3400A (5.7A) ratings. **Corrected: cathode → +5V, anode → drain node.**
- **Hierarchical label `SPRAY_GATE_GPIO9D`** — initial ERC error "no matching on parent sheet." Resolved via sheet-pin import / global label (per-session fix, confirm final method used matches actual project sheet hierarchy).

## Recommended pump (component research, not yet purchased)

SIPYTOPF-class mini submersible DC diaphragm pump. Confirmed spec (sourced, not assumed): rated 3V/4.5V, operating window 3–5V, **load rated current 0.18A (180mA)**, up to 250mA across product family at 5V. Running off +5V rail is within stated window (top end).

Sanity check at 250mA worst-case:
```
P_FET = I² × R_DS(on) = (0.25)² × 0.048Ω = 3mW — trivial, no thermal action needed
```

---

# 2. MOUNTING — SINGLE HOLE + CHASSIS-SIDE CONSTRAINT

**Decision:** rejected both "no mounting" and "4-corner mounting holes" (no board room). Rejected single-screw-only (unconstrained rotation/cantilever risk to solder joints at board edges/corners, specifically the exposed-pad ICs and connector-body leverage points).

**Final approach:**
1. **One M3 mounting hole**, top-middle edge (only available room). Non-plated (`MountingHole_3.2mm_M3`), ≥5mm center-to-edge clearance. Copper keepout (radius = hole radius + 1.5–2mm) applied to all 4 copper layers, matching ESP32 antenna keepout treatment.
2. **Chassis-side captured slot** — printed channel/rail sized to the board's 1.6mm edge thickness, constrains in-plane rotation without any PCB modification. Pure chassis-side feature.
3. **Optional chassis-side soft support** (foam/rib) at the corner farthest from both the screw and the slot — anti-sag only, not a fastening point.

**Governing reasoning:** single mount point alone permits rotation about that point under motor/blower vibration; two JGY370 motors + blower share the same chassis structure, so vibration coupling isn't confined to one axis. Effective 3-point constraint achieved with only one PCB-side modification.

**Open:** confirm chassis slot channel depth (~2mm minimum) against actual printed chassis — not yet verified against physical part.

---

# 3. PCB ORDER SPECIFICATION

| Parameter | Value | Note |
|---|---|---|
| Base Material | FR-4 | |
| Layers | 4 | Locked since Phase 5 |
| Dimensions | 70.5 × 85mm | Auto-detected from Gerbers, matches Phase 5 lock |
| PCB Qty | 5 | |
| Product Type | Industrial/Consumer electronics | |
| PCB Thickness | 1.6mm nominal | |
| **Stackup** | **JLC04161H-7628 (Standard)** | L1-L2 prepreg = 7.98mil = 0.2028mm — matches Group A's original ~0.2mm working assumption for tight GND-plane spacing. **Not** the JLC04161H-3313 option (tighter 0.092mm gap) — no calculated EMI budget justified paying for that improvement; scope-creep guard applied. |
| **Surface Finish** | **ENIG** | Kept over HASL ($17 cheaper) specifically to protect solder-joint flatness/voiding risk under U3 (TPS54331DDA) and U7/U8 (DRV8874) exposed thermal pads — the two positions most tied to the project's thermal design work. |
| Outer Copper Weight | 1oz | Locked |
| Inner Copper Weight | 0.5oz | Locked |
| **Via Covering** | **Plugged** (JLCPCB auto-upgrade from Tented, free) | Confirmed correct/superior treatment for via-in-pad under U3/U7/U8 thermal pads — resin-plugged prevents solder wicking during reflow. Accepted, not fought. |
| PCB Color | Green | Chosen for solder-joint inspection contrast, not cosmetic |
| Electrical Test | Yes (+$3) | Flying probe, cheap insurance on 24V input + dual motor driver stage |
| Silkscreen | Reference designator text deleted (cosmetic only); polarity/orientation marks (diode cathode bars, cap polarity, IC pin-1 dots, connector keying) **confirmed retained** — visually verified post-edit |
| Gold Fingers / Castellated Holes / Press-Fit / Edge Plating / Blind Slots / UL Marking / Backdrill / Humidity Card / 4-Wire Kelvin Test / Nitrogen Reflow | Skipped | No named failure mode on this board — scope discipline applied |

---

# 4. PCBA SCOPE — ASSEMBLED VS. SELF-SOLDERED

## JLCPCB-assembled (confirmed purchased via JLCPCB Parts, 24 line items)

U1 (ESP32-S3-WROOM-1-N8R2), U2 (74LVC2T45, VSSOP-8), U3 (TPS54331DDA), U4 (AMS1117-3.3), U5 (CN3704), U7/U8 (DRV8874PWPR ×2), U9 (TSOP38238), Q1 (AO4407A), Q2 (AO3400A), Q_CHG1 (AO3407A), D1 (SMBJ24A), D2/D_CHG_CAT1 (SS34), D_ORING1 (SS54), L1, L_CHG1, J8 (barrel jack), J9 (USB-C), F1 (polyfuse), SW1/SW2, C_BULK_24V1, C_OUT_LDO_1, BZPIEZO1.

**Note:** earlier session planning considered hand-soldering J8/C_BULK_24V1/BZPIEZO1/U9 given first-timer reflow inexperience. Final purchased-parts list shows all 24 committed to JLCPCB assembly — supersedes the earlier hand-solder-subset plan. PCBA Type: **Standard** (not Economic) — Economic's per-line Extended-part surcharge plus Standard-only part restrictions (moisture-sensitive parts, likely including TSOP38238) made Economic non-competitive once priced against this BOM's actual Extended-part density. Parts Selection: **By Customer** — protects every locked part decision (DDA not DR, SS54 not SS34, TI DCUR not generic clone) from algorithmic substitution.

## Self-assembled (stencil + paste + hot air reflow)

All 0603/0805 R/C passives, LEDs. User has reflow station + demonstrated paste/reflow capability (prior HDMI connector job). Practice/dry-run pass planned before committing to real boards; board 1 of 5 may be treated as a deliberate practice unit.

## Hand-solder only (THT, no paste)

J7, J10, J11, J12, J13, J15, J16, J17 (all JST connectors — correctly excluded from PCBA/BOM, confirmed via CPL/BOM audit).

---

# 5. BOM AUDIT — FINAL LOCKED PART NUMBERS

## ICs / Semiconductors / Modules

| Ref(s) | Value | LCSC # | MPN |
|---|---|---|---|
| U1 | ESP32-S3-WROOM-1-N8R2 | C2913204 | ESP32-S3-WROOM-1-N8R2 |
| U2 | 74LVC2T45 (VSSOP-8) | C15741 | SN74LVC2T45DCUR |
| U3 | TPS54331DDA | C1355528 | TPS54331DDA |
| U4 | AMS1117-3.3 | C6186 | AMS1117-3.3 |
| U5 | CN3704 | C51659 | CN3704 |
| U7, U8 | DRV8874PWPR | C1855818 | DRV8874PWPR |
| U9 | TSOP38238 | C141632 | TSOP38238 |
| Q1 | AO4407A | C16072 | AO4407A |
| Q2, Q_SPRAY1 | AO3400A | C20917 | AO3400A |
| Q_CHG1 | AO3407A | C15155 | AO3407A |
| D1 | SMBJ24A (TVS) | C19077578 | SMBJ24A |
| D2, D_CHG_CAT1, D_SPRAY1 | SS34 | C7420365 | SS34 |
| D_ORING1 | SS54 | C513478 | SS54 (Slkor — different mfr than originally sourced C22452, same spec, do not double-order) |
| L1 | 6.8µH | C341066 | YNR6045-6R8M |
| L_CHG1 | 22µH | C22463840 | SL1040-220M (molded substitute for original shielded-only lock; DCR confirmed exact match at 66mΩ; Isat/Irms not fully verified via datasheet — user confirmed "very similar specs" acceptable) |

## Connectors / Switches / Fuse / Misc

| Ref | Part | LCSC # |
|---|---|---|
| J8 | Barrel Jack | C3096093 |
| J9 | USB-C 16P | C393939 |
| F1 | Polyfuse | C5121831 |
| SW1, SW2 | Tactile switch | C42416254 |
| C_BULK_24V1 | 100µF electrolytic | C49256803 |
| C_OUT_LDO_1 | 22µF tantalum | C117030 |
| BZPIEZO1 | Buzzer | C96093 |

## Capacitors (pooled, self-assembled)

| Refs | Value | LCSC # | Notes |
|---|---|---|---|
| C_20,C_23,C_24,C_27,C_28,C_74LVC_A1,C_74LVC_B1,C_BOOT1,C_BYPASS_24V1,C_COM3,C_ESP_BYPS1,C_VG1 | 100nF | C14663 | Flagged pre-order/high-MOQ risk; alt in-stock source recommended |
| C_21, C_25, C_IN_BUCK(IN_BYPASS)1, C_IN_CHG1 | 10µF | **C440198 (50V)** | Corrected — 24V-adjacent nodes require 50V rating, not 25V |
| C_28B1, C_ESP_BULK1, C_IN_LDO1, C_OUT_CHG1 | 10µF | 25V-rated acceptable | LV-rail positions, sufficient margin |
| C_OUT_BUCK_1, C_OUT_BUCK_2 | 47µF, 10V | C76636 | 10V confirmed correct (2× margin on 5V rail) |
| C_CP_A1, C_CP_B1 | 22nF | C21122 | |
| C_SS1 | 10nF | C57112 | |
| C_EN1 | 1µF | C59302 | |
| C_COMP1 | 1nF | C77026 | C0G preferred |
| C_COMP2 | 10pF | C1634 | **C0G mandatory** |
| C_COM1 | 470pF | C27694 | C0G preferred |
| C_COM2 | 220nF | C64705 | |

## Resistors (pooled, self-assembled)

| Refs | Value | LCSC # | Sourcing |
|---|---|---|---|
| R_27,R_28,R_29,R_ADC_BOT1,R_BOOT1,R_BOT1,R_EN1,R_ENC_PD1,R_ENC_PD2,R_EN_LO1,R_GATE_PD1,R_NTC_BIAS1,R_ROM1,R_STRAP1,R_TOP1,R_20,R_21,R_22,R_23, R_PD_SPRAY1 | 10k | C167144 | Assortment book (E24) |
| R_1 | 100Ω | C22775 | Assortment book |
| R_COM2 | 120Ω | C22787 | Assortment book |
| R_CC1,R_CC2 | 5.1k | C23186 | Assortment book |
| R_ADC_TOP1,R_EN_HI1 | 100k | C25803 | Assortment book |
| R_36,R_EOC1 | 1k | C2907002 | Assortment book |
| R_30–R_35 | 180Ω | C318123 | Assortment book |
| R_BLEED_CHG1,R_FB2 | 20k | C4184 | Assortment book |
| R_SNS1 | 100mΩ, **1206** | C25334 | **Separate order — wrong package for 0603 book** |
| R_COMP1 | 66.5k | C137691 | **Separate order — not E24, sets buck loop compensation** |
| R_FB1 | 105k | C16840 | **Separate order — not E24, sets buck Vout at 5.00V; flagged pre-order/high-MOQ risk** |
| R_GATE_SPRAY | 220Ω | **Not yet sourced** | New value from spray addition |

## LEDs (separate from R/C books — books don't include LEDs)

| Ref | Color | LCSC # |
|---|---|---|
| LED_1, LED_5 | Red | C2286 |
| LED_2 | Orange | C51933298 |
| LED_3, LED_6 | Green | C2289 |
| LED_4 | Blue | C2288 |

---

# 6. STENCIL ORDER

| Field | Value |
|---|---|
| Order with PCB | Yes |
| Framework | Framed |
| Nano-Coating | Yes (+$3) — justified by planned print-cycle count (practice + 5 boards ≥ uncoated's ~5-print degradation threshold) |
| Stencil Side | Top only |
| Thickness | 0.12mm |
| Process Type | Laser cut |
| Polishing | Electropolish |
| Fiducials | **Not present in design** — hinge-tape alignment method planned instead of reopening layout |
| Aperture | Default (JLCPCB standard reduction/windowpane treatment on fine-pitch + exposed pads) |
| Remark added | "Please follow the solder paste layer only, and ignore the difference between the solder mask layer and solder paste layer." |

---

# 7. SHIPPING / ORDER LOGISTICS

- **JLCPCB shipping:** DHL Express (DDP) — $30.32, matches original Phase 5 estimate ($28.72), duty-inclusive
- **Avoided:** "My FedEx Account" option ($2.50 shown) — misread as a discount; actually a customer-carrier-account billing arrangement requiring an account number not held
- **Combine LCSC + JLCPCB orders:** confirmed supported (same customer ID, same currency, JLCPCB order placed first). Real constraint: cannot split once combined; shipping address format entered at JLCPCB checkout must be combine-compatible (cannot be edited after JLCPCB checkout completes)
- **JLCPCB "Parts Library"** ≠ LCSC.com storefront — Parts Library only stages components for a JLCPCB PCBA order, cannot ship separately. Actual distributor purchases go through lcsc.com directly, or Digi-Key/Mouser for faster domestic shipping on specific parts

---

# 8. OPEN ITEMS — NOT YET RESOLVED

1. **R_GATE_SPRAY (220Ω, 0603)** — not yet sourced anywhere
2. **Remote control purchase** — AliExpress 38kHz remote identified, NEC protocol not explicitly confirmed on listing (typical for this product class, not guaranteed). Acceptance test planned: RMT capture sketch, verify decoder returns NEC (or usable raw timing if UNKNOWN)
3. **L_CHG1 substitute (SL1040-220M)** — Isat/Irms not independently verified against original 5.5A/5.0A target; user accepted based on exact DCR match (66mΩ)
4. **Chassis mounting slot** — not yet verified against physical printed chassis dimensions
5. **100nF (C14663) and 105k (R_FB1, C16840)** — flagged pre-order/high-MOQ items; alternate in-stock LCSC listings recommended but not confirmed swapped
6. **Order numbers / tracking** — to be filled in post-purchase

---

# 9. STENCIL REFLOW TOOLING CHECKLIST

Confirmed needed beyond paste/reflow station already owned: metal/plastic squeegee, 99% IPA + lint-free wipes, non-magnetic fine-tip tweezers, magnification (loupe or USB microscope — specifically for post-reflow inspection of U2's 0.5mm-pitch leads if any hand-touch-up occurs), anti-static mat/wrist strap, Kapton tape, solder wick + flux (rework fallback). Paste mesh type (Type 3 vs. 4) and alloy profile (leaded vs. lead-free) to be confirmed against actual paste on hand before first print.

---

*Document compiled from Phase 6 working session. KiCad PCB file and actual JLCPCB order confirmation are ground truth; this document is a record, not a substitute.*
