# WCR V1 — Phase 5 Pre-Layout
## GROUP D: Pre-Route Artifacts (Documentation Pack)

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 5 — PCB Layout (Pre-Layout Planning)
**Group:** D of D — Pre-Route Artifacts
**Status:** 🟢 COMPLETE — packages A/B/C outputs for layout. Changes no upstream decision.
**Contents:** D8.1 Flat BOM | D8.2 Connector pinout table | D8.3 Decap-to-IC-pin map
**Component count:** 114 (full netlist)

> **LCSC column convention:** verified C-numbers shown where confirmed this phase.
> Everything else marked **TBD-pull** — pull the in-stock LCSC number on the LCSC
> site (network can't reach it from here). TBD ≠ unknown part; the part type/value
> is fixed, only the specific C-number/stock needs confirming. Do NOT invent
> C-numbers.

---

# D8.1 — FLAT BOM (keyed by ref designator)

## ICs / Modules / Semiconductors

| Ref | Value / Part | Package | LCSC | Notes |
|---|---|---|---|---|
| U1 | ESP32-S3-WROOM-1 | Module 18x25.5mm | TBD-pull | JLC assembles. Antenna keepout. |
| U3 | TPS54331DDA | HSOP-8 (PowerPAD) | TBD-pull | DDA variant (thermal pad). NOT DR. |
| U4 | AMS1117-3.3 | SOT-223 | C6186 | LCSC Basic. Tab=OUT. |
| U5 | CN3704 | TSSOP-16 | C51659 | Charger controller. |
| U6 | 74LVC2T45DC | SOIC-8 | TBD-pull | Level shifter. |
| U7 | DRV8874PWPR (A) | HTSSOP-16 PowerPAD | TBD-pull | JLC assembles. Thermal pad. |
| U8 | DRV8874PWPR (B) | HTSSOP-16 PowerPAD | TBD-pull | JLC assembles. Thermal pad. |
| U9 | TSOP38238 | 3-pin | TBD-pull | 38kHz IR rx. |
| Q1 | AO4407A | SOIC-8 | TBD-pull | P-FET reverse-polarity. |
| Q2 | AO3400A | SOT-23 | TBD-pull | N-FET buzzer switch. |
| Q_CHG1 | AO3407A | SOT-23 | TBD-pull | P-FET charger switch. |
| D1 | SMBJ24A (TVS) | SMB DO-214AA | TBD-pull | 24V clamp. |
| D2 | SS34 | SMA DO-214AC | TBD-pull | Buck catch diode (40V/3A). |
| D_CHG_CAT1 | SS34 | SMA DO-214AC | TBD-pull | Charger catch (pool w/ D2). |
| D_ORING1 | SS54 | SMA DO-214AC | TBD-pull | UPS OR-ing (40V/5A — MUST be SS54). |
| LED_1 | RED | 0603/0805 | TBD-pull | Status. |
| LED_2 | ORANGE | 0603/0805 | TBD-pull | Status. |
| LED_3 | GREEN | 0603/0805 | TBD-pull | Status. |
| LED_4 | BLUE | 0603/0805 | TBD-pull | Status. |
| LED_5 | RED (CHG status) | 0603/0805 | TBD-pull | CN3704 CHRG. |
| LED_6 | GREEN (DONE status) | 0603/0805 | TBD-pull | CN3704 DONE. |
| OPT1/OPT2/OPT3 | TCRT5000L | 4-lead leaded | TBD-pull | IR edge sensors x3. |
| PIEZO1 | CPI-2316-5-85T | THT/SMD | TBD-pull | Active buzzer. |

## Inductors (VERIFIED this phase)

| Ref | Value | Part | Package | LCSC | Specs |
|---|---|---|---|---|---|
| L1 | 6.8uH | Sunlord SWPA6045S6R8MT | SMD 6x6x4.5mm | C57254 | Isat 3A / Irms 4.3A / DCR 31mOhm |
| L_CHG1 | 22uH | Sunlord MWSA1004-220MT | SMD 10.5x11.5mm | C143965 | Isat 5.5A / Irms 5.0A / DCR 66mOhm |

> NOTE: netlist still shows L_CHG1=28uH — UPDATE .sch to 22uH (reselected, Sheet 3).

## Capacitors

| Ref | Value | Type | Rated V | Package | LCSC | Notes |
|---|---|---|---|---|---|---|
| C_BULK_24V1 | 100uF | Electrolytic (POLARIZED) | 35V | Through-hole | TBD-pull | 24V bulk. |
| C_BYPASS_24V1 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | 24V bypass. |
| C_IN_BUCK(IN_BYPASS)1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | Buck input. |
| C_OUT_BUCK_1 | 47uF | Ceramic X5R | 10V | 0805 | TBD-pull | Buck out. |
| C_OUT_BUCK_2 | 47uF | Ceramic X5R | 10V | 0805 | TBD-pull | Buck out (parallel). |
| C_BOOT1 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | Bootstrap. |
| C_SS1 | 10nF | Ceramic X7R (C0G pref) | 50V | 0603 | TBD-pull | Soft-start. |
| C_COMP1 | 1nF | Ceramic C0G pref | 16V | 0603 | TBD-pull | Compensation. |
| C_COMP2 | 10pF | Ceramic C0G MANDATORY | 16V | 0603 | TBD-pull | Comp HF pole. |
| C_IN_LDO1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | LDO input. |
| C_OUT_LDO_1 | 22uF | TANTALUM (POLARIZED) | 10V | Case B 3528 | TBD-pull | LDO out. ESR 0.5-3ohm mandatory. |
| C_IN_CHG1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | Charger VCC. |
| C_VG1 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | CN3704 VG bypass (VG<->VCC). |
| C_OUT_CHG1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | Charger output. |
| C_COM1 | 470pF | Ceramic C0G pref | 50V | 0603 | TBD-pull | Charger comp. |
| C_COM2 | 220nF | Ceramic X7R | 50V | 0603 | TBD-pull | Charger comp. |
| C_COM3 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | Charger comp. |
| C_EN1 | 1uF | Ceramic X7R | 16V | 0603 | TBD-pull | EN delay. |
| C_74LVC_A1 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | U6 VCCA bypass. |
| C_74LVC_B1 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | U6 VCCB bypass. |
| C_ESP_BULK1 | 10uF | Ceramic X5R | 16V | 0805 | TBD-pull | ESP32 bulk. |
| C_ESP_BYPS1 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | ESP32 HF bypass. |
| C_20 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U7 VM bypass. |
| C_21 | 10uF | Ceramic X5R | 50V | 0805/1206 | TBD-pull | U7 VM bulk. |
| C_24 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U8 VM bypass. |
| C_25 | 10uF | Ceramic X5R | 50V | 0805/1206 | TBD-pull | U8 VM bulk. |
| C_23 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U7 VCP reservoir. |
| C_27 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U8 VCP reservoir. |
| C_CP_A1 | 22nF | Ceramic X7R | 50V | 0603 | TBD-pull | U7 charge-pump fly. |
| C_CP_B1 | 22nF | Ceramic X7R | 50V | 0603 | TBD-pull | U8 charge-pump fly. |
| C_28 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | TSOP bypass. |
| C_28B1 | 10uF | Ceramic X5R | 16V | 0805 | TBD-pull | TSOP bulk. |

## Resistors (all 0603 1% unless noted)

| Ref | Value | Package | LCSC | Notes |
|---|---|---|---|---|
| R_FB1 | 105k | 0603 | TBD-pull | Buck FB top. |
| R_FB2 | 20k | 0603 | TBD-pull | Buck FB bottom. |
| R_COMP1 | 66.5k | 0603 | TBD-pull | Buck comp. |
| R_EN_HI1 | 100k | 0603 | TBD-pull | UVLO top. |
| R_EN_LO1 | 10k | 0603 | TBD-pull | UVLO bottom. |
| R_Top1 | 10k | 0603 | TBD-pull | P-FET gate div top. |
| R_Bot1 | 10k | 0603 | TBD-pull | P-FET gate div bottom. |
| R_SNS1 | 100mOhm | 1206 | TBD-pull | Kelvin sense. Confirm >=0.5W. |
| R_EOC1 | 1k | 0603 | TBD-pull | EOC program. |
| R_NTC_BIAS1 | 10k | 0603 | TBD-pull | NTC bias. |
| R_COM2 | 120 | 0603 | TBD-pull | Charger comp series. |
| R_BLEED_CHG1 | 20k | 0603 | TBD-pull | VCC bleed. |
| R_EN1 | 10k | 0603 | TBD-pull | EN pull-up. |
| R_BOOT1 | 10k | 0603 | TBD-pull | GPIO0 pull-up. |
| R_STRAP1 | 10k | 0603 | TBD-pull | GPIO45 pull-down. |
| R_ROM1 | 10k | 0603 | TBD-pull | GPIO46 pull-down. |
| R_ADC_TOP1 | 100k | 0603 | TBD-pull | ADC div top (24V — keep >=0603). |
| R_ADC_BOT1 | 10k | 0603 | TBD-pull | ADC div bottom. |
| R_CC1 | 5.1k | 0603 | TBD-pull | USB-C CC1 Rd. |
| R_CC2 | 5.1k | 0603 | TBD-pull | USB-C CC2 Rd. |
| R_1 | 100 | 0603 | TBD-pull | TSOP VS series. |
| R_20/R_21/R_22/R_23 | 10k | 0603 | TBD-pull | Encoder/signal pulls x4. |
| R_24/R_25/R_26 | 1k | 0603 | TBD-pull | TCRT5000L LED current x3. |
| R_27/R_28/R_29 | 10k | 0603 | TBD-pull | IR sensor pull-up x3. |
| R_30..R_35 | 180 | 0603 | TBD-pull | LED series x6. |
| R_36 | 1k | 0603 | TBD-pull | Q2 gate series. |
| R_GATE_PD1 | 10k | 0603 | TBD-pull | Q2 gate pull-down. |
| R_ENC_PD1/R_ENC_PD2 | 10k | 0603 | TBD-pull | Encoder pull-UP to +5V x2. |

## Connectors / Switches / Fuse

| Ref | Part | Package | LCSC | Notes |
|---|---|---|---|---|
| J7 | 3-pin header (BAT+/-/NTC) | THT | TBD-pull | Battery + NTC. |
| J8 | Barrel jack 5.5x2.1mm | THT | TBD-pull | 24V DC input. |
| J9 | USB-C 2.0 16P receptacle | SMD | TBD-pull | Power+program. |
| J1/J13 | 3-pin JST (encoder) | THT | TBD-pull | Motor B/A encoders. |
| J10/J11 | 2-pin JST (motor out) | THT | TBD-pull | Motor A/B drive. |
| J12 | 2-pin JST (blower PWM) | THT | TBD-pull | Blower signal. |
| J15/J16/J17 | 3-pin JST (IR sensor) | THT | TBD-pull | IR edge x3. |
| SW1 | Tactile (BOOT) | SMD/THT | TBD-pull | GPIO0->GND. |
| SW2 | Tactile (RESET) | SMD/THT | TBD-pull | EN->GND. |
| F1 | Polyfuse Ihold 4A/30V | 1812 | TBD-pull | 24V input protect. |

## BOM unique-value rollup (for ordering)

| Value | Qty | Refs |
|---|---|---|
| 100nF ceramic | ~12 | bypass/decap across all sheets |
| 10uF ceramic | ~7 | bulk decap |
| 10k 0603 | ~14 | pulls/dividers |
| 180 0603 | 6 | LED series |
| 1k 0603 | 5 | LED current/gate/EOC |
| 47uF | 2 | buck output |
| (others) | 1-3 each | see per-ref above |

---

# D8.2 — CONNECTOR PINOUT TABLE (harness routing + chassis)

Traced from netlist. Feeds 3D chassis harness routing + Group A connector placement.

| Connector | Function | Pin | Net | Wire (suggested) |
|---|---|---|---|---|
| **J8** | 24V DC input (barrel) | 1 | +24V_RAW (via F1) | Red |
| | | 2 | GND | Black |
| **J7** | Battery + NTC | 1 | BAT_OUT_NODE (BAT+) | Red |
| | | 2 | GND (BAT-) | Black |
| | | 3 | NTC_NODE | White |
| **J10** | Motor A drive | 1 | MOTORA_N_NODE | — |
| | | 2 | MOTORA_P_NODE | — |
| **J11** | Motor B drive | 1 | MOTORB_N_NODE | — |
| | | 2 | MOTORB_P_NODE | — |
| **J13** | Motor A encoder | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | ENC_A_5V | Signal |
| **J1** | Motor B encoder | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | ENC_B_5V | Signal |
| **J12** | Blower PWM signal | 1 | GND | Black |
| | | 2 | PWM_BLOWER | Signal |
| **J15** | IR sensor 1 | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | IR_SENS_1 | Signal |
| **J16** | IR sensor 2 | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | IR_SENS_2 | Signal |
| **J17** | IR sensor 3 | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | IR_SENS_3 | Signal |
| **J9** | USB-C 2.0 | A1/B1/S1/A12/B12 | GND + shield | — |
| | | A5 | CC1_NODE | (Rd 5.1k) |
| | | B5 | CC2_NODE | (Rd 5.1k) |
| | | A6/B6 | USB_DP | D+ (matched pair) |
| | | A7/B7 | USB_DN | D- (matched pair) |
| | | A4/B4/A9/B9 | VBUS — NC | (board powered from J8) |
| | | A8/B8 | SBU1/SBU2 — NC | — |

**Notes for chassis harness:**
- WS7040 blower: driven by external driver board; J12 carries only the PWM
  signal + GND to that board (not the blower's 24V/phase wires).
- Motor connectors J10/J11 (drive) + J13/J1 (encoders) pair up per motor —
  route each motor's 2 connectors together to its JGY370.
- 5 connectors carry +5V (J1/J13/J15/J16/J17) — these set the +5V distribution
  fan-out on the board.
- All JST connectors edge-placed (Group A connector-perimeter constraint).

---

# D8.3 — DECAP-TO-IC-PIN MAP (placement, Group B place-first)

Each decoupling/bypass cap mapped to the IC pin it serves. **Layout rule: place
each cap as close as physically possible to the listed pin, return via shortest
path to GND/reference.** Ordered by placement priority.

## U3 TPS54331 (buck) — Group B place-first #1

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_IN_BUCK | 10uF | VIN pin (hot loop input) | TIGHTEST — input hot loop |
| C_BYPASS_24V1 | 100nF | VIN HF bypass | At VIN pin |
| C_BOOT1 | 100nF | BOOT<->PH | Across BOOT-PH |
| C_OUT_BUCK_1/2 | 47uF x2 | +5V output | At L1 output / load |
| C_SS1 | 10nF | SS pin | At SS |
| C_COMP1/C_COMP2 | 1nF/10pF | COMP pin | At COMP (short) |
| C_BULK_24V1 | 100uF | 24V bus bulk | Near input, less critical distance |

## U7 / U8 DRV8874 (motor drivers) — Group B place-first #2

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_21 (U7) / C_25 (U8) | 10uF | VM bulk | TIGHT at VM/PGND (di/dt loop) |
| C_20 (U7) / C_24 (U8) | 100nF | VM HF bypass | At VM pin |
| C_23 (U7) / C_27 (U8) | 100nF | VCP reservoir | At VCP pin |
| C_CP_A1 (U7) / C_CP_B1 (U8) | 22nF | CPH<->CPL charge-pump fly | Across CPH-CPL, tight |

## U5 CN3704 (charger) — Group B place-first #3

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_IN_CHG1 | 10uF | VCC input | At VCC (pin 15) |
| C_VG1 | 100nF | VG<->VCC bypass | TIGHT at VG (pin 1), return to PGND/GND |
| C_OUT_CHG1 | 10uF | Battery output | At BAT_OUT |
| C_COM1/C_COM2/C_COM3 | 470pF/220nF/100nF | Loop comp pins 8/9/11 | At respective COM pins |

## U1 ESP32-S3

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_ESP_BULK1 | 10uF | 3V3 bulk | At module 3V3 pin |
| C_ESP_BYPS1 | 100nF | 3V3 HF bypass | TIGHT at 3V3 pin |
| C_EN1 | 1uF | EN RC delay | At EN pin |

## U6 74LVC2T45

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_74LVC_A1 | 100nF | VCCA (3.3V) | At VCCA pin |
| C_74LVC_B1 | 100nF | VCCB (5V) | At VCCB pin |

## U4 AMS1117

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_IN_LDO1 | 10uF | IN (5V) | At IN pin |
| C_OUT_LDO_1 | 22uF tant | OUT (3.3V) | At OUT pin — tantalum for stability |

## U9 TSOP38238

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_28 | 100nF | VS (with R_1 RC filter) | At VS pin |
| C_28B1 | 10uF | VS bulk | At VS pin |

---

# GROUP D — COMPLETE

All three artifacts produced:
- D8.1 Flat BOM (114 parts, keyed by ref, LCSC verified where known / TBD-pull else)
- D8.2 Connector pinout (11 connectors, netlist-traced, harness-ready)
- D8.3 Decap-to-IC-pin map (placement priority per Group B)

# PHASE 5 PRE-LAYOUT — COMPLETE (Groups A/B/C/D all done)

| Group | Deliverable | Status |
|---|---|---|
| A | Envelope (85x70, 4-layer stackup, net classes/widths) | DONE |
| B | Electrical integrity (single GND plane partition, place-first loops) | DONE |
| C | Library/data (4-sheet audit + JLCPCB DFM rules) | DONE |
| D | Doc pack (BOM, pinout, decap map) | DONE |

# BEFORE LAYOUT — final to-do (carried items, not blockers)
1. Pull LCSC C-numbers for all TBD-pull parts on LCSC site.
2. Update .sch: L_CHG1 28uH -> 22uH (MWSA1004-220MT).
3. Confirm R_SNS1 1206 >=0.5W rating.
4. Lock board outline + connector XY from finished Fusion chassis.
5. Enter C7 DRC constraints + net classes into KiCad Board Setup.

# THEN -> PCB LAYOUT PROPER
Placement order: Group B place-first loops (buck -> motor drivers -> charger ->
antenna keepout), then connectors (perimeter), then signal. Route per C7 net
classes. DRC continuously. JLCPCB DFM check on Gerbers before order.

*Document: WCR_Phase5_GroupD_DocPack.md*
