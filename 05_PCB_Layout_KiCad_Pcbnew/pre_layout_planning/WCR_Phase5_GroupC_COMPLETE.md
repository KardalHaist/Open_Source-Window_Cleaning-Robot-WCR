# WCR V1 — Phase 5 Pre-Layout
## GROUP C: Library / Data Correctness — COMPLETE (All 4 Sheets)

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 5 — PCB Layout (Pre-Layout Planning)
**Group:** C of D — Library / Data Correctness
**Status:** 🟢 COMPLETE — ZERO open flags across all 4 sheets + C7 DFM rules
**Sheets:** PWR_Rails | MCU_Peripherals | Battery_Charger | Motor_Sensing
**Includes:** C6 (footprint/type/voltage audit, all sheets) + C7 (JLCPCB DFM rules for KiCad Board Setup)
**Method:** Working voltage derived from netlist connectivity on all caps; parts
confirmed against current netlist (ground truth) + Phase 4 audit docs per sheet.
**Source-of-truth rule:** NETLIST wins where it disagrees with any Phase 4 doc.

---

# DERATING RULES (applied board-wide)

| Type | Derating | Reason |
|---|---|---|
| Ceramic MLCC (X5R/X7R) | >= 2x working V | DC-bias capacitance loss |
| Tantalum | >= 2x working V | Fails SHORT — reliability necessity |
| Electrolytic / polymer | >= 1.5x working V | Standard margin |

**Hand-solder floor:** passives 0603; ICs SOIC/SOT/TSSOP visible leads;
thermal-pad ICs (TPS54331, DRV8874 x2) assigned to JLCPCB assembly.

---

# ═══════════════════════════════════════
# SHEET 1 — PWR_Rails
# TPS54331 Buck + AMS1117 LDO + 24V Protection
# ═══════════════════════════════════════

## S1 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_BULK_24V1 | 100uF | +24V | 24V | Electrolytic polarized | 35V | Through-hole |
| C_BYPASS_24V1 | 100nF | +24V | 24V | Ceramic X7R | 50V | 0603 |
| C_IN_BUCK(IN_BYPASS)1 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805 |
| C_OUT_BUCK_1 | 47uF | +5V | 5V | Ceramic X5R | 10V (16V optional) | 0805 |
| C_OUT_BUCK_2 | 47uF | +5V | 5V | Ceramic X5R | 10V (16V optional) | 0805 |
| C_BOOT1 | 100nF | BOOT<->PH_NODE | bootstrap | Ceramic X7R | 50V | 0603 |
| C_SS1 | 10nF | SS->GND | <5V | Ceramic X7R (C0G pref) | 50V | 0603 |
| C_COMP1 | 1nF | comp net | <5V | Ceramic C0G preferred | 16V | 0603 |
| C_COMP2 | 10pF | comp->GND | <5V | Ceramic C0G MANDATORY | 16V | 0603 |
| C_IN_LDO1 | 10uF | +5V | 5V | Ceramic X5R | 50V / 16V min | 0805 |
| C_OUT_LDO_1 | 22uF | +3.3V | 3.3V | TANTALUM ONLY | 10V | Tant Case B (3528) |

> C_COMP2 (10pF): C0G mandatory — X7R unstable at this value.
> C_OUT_LDO_1: tantalum mandatory — AMS1117 requires ESR 0.5-3 ohm for loop
> stability. Ceramic substitution causes oscillation. Non-negotiable.
> C_BULK_24V1: polarized footprint, correct polarity mark required.

## S1 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| J8 | Barrel jack 5.5x2.1mm | Through-hole | DC input |
| F1 | Polyfuse Ihold 4A / 30V | 1812 SMD | Hold>=continuous, trip sane vs 6.6A peak |
| Q1 | AO4407A | SOIC-8 | P-FET reverse-polarity. Vgs=-12V (within +-20V) |
| D1 | SMBJ24A TVS | SMB (DO-214AA) | Vbr_max 29.6V vs CN3704 30V abs max (0.4V margin) |
| D2 | SS34 40V/3A | SMA (DO-214AC) | Buck catch diode. Without it PH rings ~-18.8V -> kills U3 |
| L1 | 6.8uH | SWPA6045S6R8MT — 6x6x4.5mm shielded | Isat 3A / Irms 4.3A / DCR 31mOhm. LCSC C57254 |
| U3 | TPS54331DDA | HSOP-8 exposed pad | THERMAL PAD -> GND + via stitching. JLC assembles |
| U4 | AMS1117-3.3 | SOT-223 | Back-tab = heatsink. TAB=OUT (+3.3V). Large copper pour mandatory |
| R_FB1 | 105k 1% | 0603 | Vout = 0.8*(1+105k/20k) = 4.99V |
| R_FB2 | 20k 1% | 0603 | FB divider bottom |
| R_COMP1 | 66.5k 1% | 0603 | Post-WEBENCH value (Phase 4 doc said 100k — stale) |
| R_EN_HI1 | 100k | 0603 | EN/UVLO divider top |
| R_EN_LO1 | 10k | 0603 | EN/UVLO divider bottom |
| R_Top1 | 10k | 0603 | P-FET gate divider top |
| R_Bot1 | 10k | 0603 | P-FET gate divider bottom |

## S1 — L1 INDUCTOR VERIFICATION

```
5V rail load (derived from netlist): ~0.81A
dI_L = (5*19)/(24*6.8e-6*570e3) = 1.02A ripple
I_peak = 0.81 + 0.51 = 1.32A
Isat 3.0A / 1.32A = 2.3x margin — PASS
```

Phase 4 Bourns SRR1260-150Y (15uH) is WRONG VALUE — do not carry to BOM.

## S1 — NETLIST CHANGES FROM PHASE 4
- L1: 15uH -> 6.8uH; new part SWPA6045S6R8MT (C57254)
- C_COMP: 10nF -> C_COMP1 1nF + C_COMP2 10pF (post-WEBENCH)
- R_COMP1: 100k -> 66.5k (post-WEBENCH)
- C_OUT_LDO_1: 10uF -> 22uF tantalum Case B
- D2: generic -> SS34 | U3: DR -> DDA HSOP-8

---

# ═══════════════════════════════════════
# SHEET 2 — MCU_Peripherals
# ESP32-S3 + 74LVC2T45 + USB-C + ADC sense + Switches
# ═══════════════════════════════════════

## S2 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_EN1 | 1uF | EN_RC<->GND | 3.3V | Ceramic X7R | 16V | 0603 |
| C_74LVC_A1 | 100nF | +3.3V | 3.3V | Ceramic X7R | 16V (50V from pool OK) | 0603 |
| C_74LVC_B1 | 100nF | +5V | 5V | Ceramic X7R | 16V (50V from pool OK) | 0603 |
| C_ESP_BULK1 | 10uF | +3.3V | 3.3V | Ceramic X5R | 16V | 0805 |
| C_ESP_BYPS1 | 100nF | +3.3V | 3.3V | Ceramic X7R | 16V | 0603 |

> All ceramic, non-polarized. tau = R_EN * C_EN = 10k * 1uF = 10ms (meets
> Espressif >=10ms EN hold requirement).
> C_ESP_BULK/BYPS not in Phase 4 doc — netlist additions, correctly placed.

## S2 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| U1 | ESP32-S3-WROOM-1 | Castellated 18x25.5mm | ANTENNA KEEPOUT at board edge — no copper any layer. JLC assembles. |
| U6 | 74LVC2T45DC | SOIC-8 | Level shifter B->A (5V->3.3V). DIR tied GND. |
| R_EN1 | 10k 1% | 0603 | EN pull-up |
| R_BOOT1 | 10k 1% | 0603 | GPIO0 pull-up. Holds HIGH = normal boot |
| R_STRAP1 | 10k 1% | 0603 | GPIO45 pull-down. Locks VDD_SPI=3.3V |
| R_ROM1 | 10k 1% | 0603 | GPIO46 pull-down. ROM debug disabled |
| R_ADC_TOP1 | 100k 1% | 0603 | +24V divider top. Keep >=0603 (24V across body) |
| R_ADC_BOT1 | 10k 1% | 0603 | Divider bottom. QUIET region (ADC1_CH7) |
| SW1 | SW_Boot | SMD/THT tactile | GPIO0->GND. Pull-up on node, switch to GND. Topology verified. |
| SW2 | SW_RESET | SMD/THT tactile | EN_RC_NODE->GND. |
| J9 | USB-C 2.0 16P receptacle | SMD 16P | VBUS=NC. USB_DIFF net class. D+/D- short matched pair. |
| R_CC1 | 5.1k 1% | 0603 | CC1 Rd sink ID per USB-C Table 4-25 |
| R_CC2 | 5.1k 1% | 0603 | CC2 Rd. (Phase 4 fixed from wrong 10k) |

## S2 — BOOT / RESET TOPOLOGY (verified)

```
BOOT (SW1):
  +3.3V --[ R_BOOT 10k ]--+-- GPIO0
                          |
                      [ SW1 ]
                          |
                         GND
  Press current: 3.3V/10k = 0.33mA. GPIO0 reads ~0V = download mode.

RESET (SW2):
  EN_RC_NODE --[ SW2 ]-- GND
  Press -> EN LOW -> chip reset.

Programming sequence: hold SW1, tap SW2, release SW1 -> download mode.
```

## S2 — ADC DIVIDER NOTE
V_ADC = 24 * 10k/110k = 2.18V (adapter present), 1.30V (battery-only).
Firmware threshold ~1.636V. R_ADC_TOP/BOT = QUIET region (Group B).
Firmware Phase 7: ADC_ATTEN_DB_11 required (default DB_0 saturates at 0.8V).

## S2 — NETLIST ADDITIONS BEYOND PHASE 4 DOC
- C_ESP_BULK1, C_ESP_BYPS1 (ESP32 decoupling)
- SW1 (SW_Boot), SW2 (SW_RESET) — resolves action A20
- Real Sheet 2 count: 18 parts (doc listed 14)

---

# ═══════════════════════════════════════
# SHEET 3 — Battery_Charger
# CN3704 4S Buck Charger + UPS OR-ing
# ═══════════════════════════════════════

## S3 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_IN_CHG1 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805 |
| C_VG1 | 100nF | VG<->+24V | ~8V (VG internal reg) | Ceramic X7R | 50V | 0603 |
| C_OUT_CHG1 | 10uF | BAT_OUT | 16.8V (4S CV max) | Ceramic X5R | 50V / 35V min | 0805 |
| C_COM1 | 470pF | COM1->GND | <5V | Ceramic C0G pref | 50V | 0603 |
| C_COM2 | 220nF | COM2_RC->GND | <5V | Ceramic X7R | 50V | 0603 |
| C_COM3 | 100nF | COM3->GND | <5V | Ceramic X7R | 50V | 0603 |

> All ceramic, non-polarized. C_VG: bypass between VG (pin1) and VCC (pin15)
> NOT to GND — this is a supply bypass, not a decoupling cap to ground.
> C_COM values are fixed by CN3704 datasheet p.7 — do not substitute.

## S3 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| U5 | CN3704 | TSSOP-16 | LCSC C51659. Pin1=VG (NOT VCC). Pin10=test->GND. Pin12=NC. |
| Q_CHG1 | AO3407A | SOT-23 | P-FET buck switch. Pin1=G/2=S/3=D. Vgs_on=-8V, Vds 30V. |
| D_CHG_CAT1 | SS34 40V/3A | SMA (DO-214AC) | Catch/freewheel diode (pool) |
| D_ORING1 | SS54 40V/5A | SMA (DO-214AC) | UPS OR-ing. MUST be SS54 — SS34(3A) insufficient. Anode->BAT, Cathode->+24V |
| L_CHG1 | 22uH | MWSA1004-220MT — 10.5x11.5x4.0mm | Isat 5.5A / Irms 5.0A / DCR 66mOhm. LCSC C143965. Reserve ~12x12mm in NOISY region |
| R_SNS1 | 100mOhm | 1206 | Kelvin sense. I_CH=2A. P=0.4W/0.5W=1.25x. Confirm >=0.5W when pulling part |
| R_EOC1 | 1k 1% | 0603 | I_EOC = 196mA = C/10 |
| R_NTC_BIAS1 | 10k 1% | 0603 | NTC parallel bias. Prevents floating TEMP |
| R_COM2 | 120R 1% | 0603 | COM2 comp series R |
| R_BLEED_CHG1 | 20k 1% | 0603 | VCC sleep-mode bleed (pool) |
| J7 | 3-pin JST-XH | Through-hole | BAT+/BAT-/NTC |

## S3 — L_CHG1 INDUCTOR VERIFICATION

```
Vin=24V, Vout=16.8V (4S CV), f_sw=300kHz, I_CH=2.0A
D = 16.8/24 = 0.70
dI_L = 16.8*7.2/(24*22e-6*300e3) = 0.76A (ripple ratio 38%)
I_peak = 2.0 + 0.38 = 2.38A
Isat 5.5A / 2.38A = 2.3x — PASS
Irms 5.0A / 2.0A  = 2.5x — PASS
DCR loss = 2.0^2 * 0.066 = 264mW (acceptable on 10.5x11.5mm body)
```

28uH was the ideal ripple target (30%) but no sourceable >=3A Isat part exists
in that value. 22uH at 38% ripple is within standard 20-40% range. Metal-alloy
core saturates gracefully (soft knee). Phase 4 SRR1260-4R7Y (4.7uH) is WRONG
VALUE — do not carry to BOM.

## S3 — NETLIST CHANGES FROM PHASE 4
- L_CHG1: 4.7uH -> 28uH (user) -> 22uH (reselected); part MWSA1004-220MT (C143965)
- All other values match Phase 4 Rev C

---

# ═══════════════════════════════════════
# SHEET 4 — Motor_Sensing
# DRV8874 x2 + Encoders + IR + Buzzer + LEDs
# ═══════════════════════════════════════

## S4 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_20 | 100nF | +24V | 24V | Ceramic X7R | 50V | 0603 |
| C_21 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805/1206 |
| C_24 | 100nF | +24V | 24V | Ceramic X7R | 50V | 0603 |
| C_25 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805/1206 |
| C_23 | 100nF | VCP<->+24V | bootstrap | Ceramic X7R | 50V | 0603 |
| C_27 | 100nF | VCP<->+24V | bootstrap | Ceramic X7R | 50V | 0603 |
| C_CP_A1 | 22nF | CPH<->CPL (U7) | charge-pump | Ceramic X7R | 50V | 0603 |
| C_CP_B1 | 22nF | CPH<->CPL (U8) | charge-pump | Ceramic X7R | 50V | 0603 |
| C_28 | 100nF | TSOP VS | 3.3V | Ceramic X7R | 16V | 0603 |
| C_28B1 | 10uF | TSOP VS | 3.3V | Ceramic X5R | 16V | 0805 |

> All ceramic, non-polarized. C_CP (22nF) is datasheet-mandated — no substitution.
> C_21/C_25 (10uF 24V): consider 1206 X7R for better DC-bias capacitance retention
> during motor PWM switching (optional upgrade, 50V X5R 0805 meets derating).

## S4 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| U7 | DRV8874PWPR (Motor A) | HTSSOP-16 PowerPAD | THERMAL PAD (pin17) -> GND + via array. JLC assembles. VREF=+3.3V. |
| U8 | DRV8874PWPR (Motor B) | HTSSOP-16 PowerPAD | Same thermal pad requirement. |
| U9 | TSOP38238 | 3-pin | VS via R_1 (100R) + C_28/C_28B1. 38kHz IR rx. |
| OPT1/OPT2/OPT3 | TCRT5000L | 4-lead leaded | Wire by pin number (duplicate C label hazard). LED R=1k -> 3.75mA (5-8mm range, intentional). |
| Q2 | AO3400A | SOT-23 | N-FET buzzer switch. Pin1=G/2=S/3=D. Vgs(th)max 1.45V, overdrive 1.85V. Gate: R_36 (1k series) + R_GATE_PD1 (10k->GND). |
| PIEZO1 | CPI-2316-5-85T | THT/SMD | Active piezo, ~30-40mA, low-side Q2. |
| LED_1..LED_4 | RED/ORG/GRN/BLU | 0603/0805 | Series R 180R (R_30-33) -> ~7mA |
| LED_5/LED_6 | CHG/DONE status | 0603/0805 | CN3704 open-drain driven. Series R 180R (R_34/35). |
| R_1 | 100R | 0603 | TSOP VS series RC filter |
| R_20/21/22/23 | 10k | 0603 | Encoder/signal pulls (pool) |
| R_24/25/26 | 1k | 0603 | TCRT5000L LED current (pool) |
| R_27/28/29 | 10k | 0603 | IR sensor phototransistor pull-up ->+3.3V (pool) |
| R_30..R_35 | 180R | 0603 | LED series (pool) |
| R_36 | 1k | 0603 | Q2 gate series |
| R_GATE_PD1 | 10k | 0603 | Q2 gate pull-down -> GND (pool) |
| R_ENC_PD1/PD2 | 10k | 0603 | Encoder pull-UP -> +5V (PD name is legacy, wired as pull-up) |

## S4 — DRV8874 THERMAL PAD (mandatory)
Via array from L1 exposed pad -> L2 GND plane -> L4 GND fill on both U7 and U8.
Local VM decap (C_20/C_21 for U7, C_24/C_25 for U8) must sit RIGHT at VM/PGND
pins — this is the high-di/dt loop (Group B place-first #2). Both drivers in the
NOISY region near motor connectors.

## S4 — NETLIST RECONCILIATION
No drift from Phase 4 Rev E. All values confirmed.

---

# ═══════════════════════════════════════
# BOARD-WIDE SUMMARY
# ═══════════════════════════════════════

## THERMAL-PAD PARTS (via stitching mandatory in layout)

| Ref | IC | Package | Pad connects to |
|---|---|---|---|
| U3 | TPS54331DDA | HSOP-8 exposed pad | GND |
| U4 | AMS1117-3.3 | SOT-223 back-tab | +3.3V (TAB=OUT) |
| U7 | DRV8874PWPR (A) | HTSSOP-16 PowerPAD | GND |
| U8 | DRV8874PWPR (B) | HTSSOP-16 PowerPAD | GND |

## POLARIZED PARTS (correct polarity mark mandatory)

| Ref | Type | Sheet |
|---|---|---|
| C_BULK_24V1 | Electrolytic, through-hole | Sheet 1 |
| C_OUT_LDO_1 | Tantalum Case B (3528) | Sheet 1 |

All other caps board-wide = ceramic (non-polarized).

## C0G DIELECTRIC REQUIRED

| Ref | Value | Reason |
|---|---|---|
| C_COMP2 | 10pF | **Mandatory** — X7R unstable at this value |
| C_COMP1 | 1nF | Preferred |
| C_SS1 | 10nF | Preferred |
| C_COM1 | 470pF | Preferred |

## CONFIRMED INDUCTORS (both selected + datasheet-verified)

| Ref | Value | Part | LCSC | Isat | Irms | DCR |
|---|---|---|---|---|---|---|
| L1 | 6.8uH | Sunlord SWPA6045S6R8MT | C57254 | 3.0A | 4.3A | 31mOhm |
| L_CHG1 | 22uH | Sunlord MWSA1004-220MT | C143965 | 5.5A | 5.0A | 66mOhm |

## LARGE FOOTPRINTS (budget against 85x70mm board)

| Part | Footprint size | Location |
|---|---|---|
| U1 ESP32-S3-WROOM-1 | 18x25.5mm + antenna keepout | Board edge |
| L_CHG1 MWSA1004-220MT | 10.5x11.5mm (reserve 12x12mm) | NOISY region |
| L1 SWPA6045S6R8MT | 6x6x4.5mm | NOISY region (near buck) |
| C_BULK_24V1 | Through-hole (TBD body) | Near 24V input |
| 11 connectors (J-series) | ~50mm² avg, edge-placed | Board perimeter |

## PLACEMENT INTENT (ties to Group B)

| Region | Parts |
|---|---|
| NOISY | U3 TPS54331, U5 CN3704, U7/U8 DRV8874, Q_CHG1, L1, L_CHG1, D_CHG_CAT1, D_ORING1, C_BULK_24V1, 24V decaps, motor/blower connectors |
| QUIET | OPT1-3 TCRT5000L, U9 TSOP38238, R_ADC_TOP1/BOT1, R_NTC_BIAS1 |
| NEUTRAL | U1 ESP32-S3, U6 74LVC2T45, J9 USB-C, LEDs, PIEZO1/Q2, SW1/SW2 |

## ITEMS CARRIED TO PLACEMENT / BRING-UP (not flags)

1. C_21/C_25/C_IN_BUCK DC-bias retention — optional 1206 X7R upgrade.
2. R_SNS1 1206: confirm rated >=0.5W when pulling LCSC part.
3. L_CHG1 12x12mm fit vs 85x70 board — verify in placement.
4. 5V rail load: bench-verify at bring-up (Phase 8).
5. SW node scope at first power-on (Phase 8 A9).

---

# ═══════════════════════════════════════
# C7 — JLCPCB DFM RULES (KiCad Board Setup)
# ═══════════════════════════════════════

Values for KiCad **Board Setup -> Design Rules -> Constraints / Net Classes**.
Source: JLCPCB published capabilities (verified). Process target: standard
4-layer, 1oz outer copper, 0.5oz-1oz inner, 1.6mm thickness, through-hole vias.

> **Design philosophy:** use the RECOMMENDED-for-yield floor, NOT the absolute
> minimum. JLCPCB can etch 3.5-4mil on 4-layer, but yield drops. A first-spin
> maker board should sit at 6mil/6mil and 0.3mm drill — comfortably inside the
> process so the board comes back right the first time. Tighten only where a
> specific part footprint forces it.

## C7.1 — Trace width / spacing

| Parameter | JLCPCB capability | **Set in DRC (recommended floor)** | Reason |
|---|---|---|---|
| Min trace width (4-layer, 1oz) | 3.5mil absolute / 6mil recommended | **6mil (0.152mm)** | Yield + reliability headroom |
| Min trace spacing | 3.5mil absolute / 6mil recommended | **6mil (0.152mm)** | Same |
| Min clearance (copper-copper) | — | **6mil (0.152mm)** | Matches spacing |
| Copper-to-edge clearance | 0.3mm min | **0.3mm (11.8mil)** | Board-edge keepout |

## C7.2 — Vias

| Parameter | JLCPCB capability | **Set in DRC** | Reason |
|---|---|---|---|
| Min via hole (drill) | 0.15mm (multilayer) / 0.3mm recommended | **0.3mm (0.0118")** | <0.3mm = "small hole" surcharge + lower yield |
| Min via diameter (pad) | drill + 0.3mm annular | **0.6mm (0.0236")** | 0.3mm drill + 0.15mm ring each side |
| Min annular ring | 0.13-0.15mm | **0.15mm (5.9mil)** | Drill-registration tolerance (~3mil) margin |
| Aspect ratio (thickness/drill) | <=10:1 | 1.6/0.3 = 5.3:1 OK | Plating reliability |

> Standard signal via to set as KiCad default: **0.6mm pad / 0.3mm drill.**
> Avoids the small-hole surcharge entirely.

## C7.3 — Drill / holes (through-hole parts)

| Parameter | **Set** | Reason |
|---|---|---|
| Min PTH drill | 0.3mm | Same small-hole threshold |
| Drill increment | 0.05mm | JLCPCB drill-bit steps |
| Min PTH pad | drill + 0.3mm | Annular ring both sides |

## C7.4 — Silkscreen / mask (DRC + DRC-adjacent)

| Parameter | **Set** | Reason |
|---|---|---|
| Min silkscreen text height | 1mm (0.8mm absolute) | Legibility after fab |
| Min silkscreen line width | 0.15mm | Print resolution |
| Solder mask expansion | 0.05mm (typical) | Prevents exposed copper / bridging |
| Silkscreen over pad/via | DISALLOW | Mask misregistration |

## C7.5 — CASCADE RESOLUTION: C7 floor vs Group A trace widths

The cascade flag (Task 7 floor colliding with Task 3 widths) RESOLVES cleanly —
the 6mil floor is far below every power width, so no conflict. The REAL
interaction is **via current capacity**, not trace width.

Group A widths vs the 6mil DRC floor:

| Net class (Group A) | Required width | 6mil floor | Conflict? |
|---|---|---|---|
| POWER_24V (pour) | 3.56mm if traced (pour used) | 0.152mm | No — pour |
| MOTOR_OUT | 0.8mm (top) | 0.152mm | No (5x over floor) |
| POWER_5V | 0.6mm | 0.152mm | No |
| POWER_3V3 | 0.4mm | 0.152mm | No |
| SIGNAL | 0.25mm | 0.152mm | No |

**No width collision.** Every power trace is well above the 6mil floor; signal
traces sit at 0.25mm (1.6x the floor). The DRC floor is a safety net, not a
constraint that fights the design.

### The actual cascade: VIA current capacity

Rule: one 0.3mm via, 1oz copper ~= 1A. Where a power net changes layers, a
single via is NOT enough — stitch with multiple vias:

| Net | Current | Min vias (1A each) | **Use (w/ margin)** |
|---|---|---|---|
| POWER_24V pour transition | 3.0A | 3 | **4 vias** |
| L_CHG charger path | 2.0A | 2 | **3 vias** |
| MOTOR_OUT (per branch) | 1.8A | 2 | **3 vias** |
| POWER_5V | 0.81A | 1 | **2 vias** |
| POWER_3V3 | 0.5A | 1 | **2 vias** |

**Layout rule (carry into routing):** any power-net layer transition uses a via
ARRAY per the count above, never a single via. The DRV8874 and TPS54331 thermal
pads already use via arrays for heat — those double as current vias. The 24V
pour on L3 connects to L1/L4 via stitched arrays inherently.

## C7.6 — KiCad Net-Class table (combines Group A + C7)

Set these in **Board Setup -> Net Classes**:

| Net class | Trace width | Clearance | Via size/drill | Members |
|---|---|---|---|---|
| POWER_24V | 2.0mm (stub) / pour | 0.3mm | 0.6/0.3 x4 array | +24V, VM, blower feed |
| MOTOR_OUT | 0.8mm | 0.2mm | 0.6/0.3 x3 | DRV8874 OUT->motors |
| POWER_5V | 0.6mm | 0.15mm | 0.6/0.3 x2 | +5V |
| POWER_3V3 | 0.4mm | 0.15mm | 0.6/0.3 x2 | +3.3V |
| CHARGER | 0.8mm | 0.2mm | 0.6/0.3 x3 | SW_NODE_CHG, CSP, BAT path |
| SWITCH_NODE | minimal (small) | 0.15mm | 0.6/0.3 | TPS54331 SW, CN3704 sw — KEEP SMALL |
| USB_DIFF | 0.25mm matched | 0.15mm | 0.6/0.3 | USB_DP/DN (short matched pair, no formal 90ohm) |
| DEFAULT/SIGNAL | 0.25mm | 0.15mm | 0.6/0.3 | everything else |

> Before routing: enter C7.1-C7.4 as global constraints, then this net-class
> table. Run DRC continuously, not just at the end. Run JLCPCB's free DFM tool
> on the Gerbers before ordering as a final cross-check.

---

# GROUP C — FULLY COMPLETE (C6 + C7)

All four sheets audited (C6), all parts have confirmed footprint/type/voltage,
zero open flags. DFM rules defined (C7) and reconciled against Group A widths —
no width conflict; via-current stitching rule established. Ready for layout.

# NEXT — REMAINING PHASE 5 PRE-LAYOUT

- **Group D:** Documentation pack — flat BOM with LCSC part numbers,
  connector pinout table (11 J-connectors), decap-to-IC-pin map.
- **PCB layout proper** (placement order set by Group B; constraints by C7).

*Document: WCR_Phase5_GroupC_COMPLETE.md*
*Combines: Sheet1_PWR / Sheet2_MCU / Sheet3_Charger / Sheet4_Motor + C7 DFM*
