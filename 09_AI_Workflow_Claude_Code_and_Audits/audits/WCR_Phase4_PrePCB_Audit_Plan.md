# WCR Phase 4 — Pre-PCB Schematic Audit Plan
**Document Purpose:** Defines the exact session structure, file uploads, datasheets, and prompt for each audit session before advancing to Phase 5 PCB layout.
**AI Model for Audit Sessions:** Claude Opus (Adaptive)
**Total Sessions:** 5
**Schematic File Sizes (for context awareness):**
- `Motor_Sensing.kicad_sch` — 12,751 lines (largest)
- `PWR_Rails.kicad_sch` — 7,937 lines
- `MCU_Peripherals.kicad_sch` — 5,777 lines
- `Battery_Charger.kicad_sch` — 4,984 lines
- `WCR_V1_Root.kicad_sch` — 1,082 lines
- `WCR_V1_NETLIST.net` — 2,725 lines

---

## Audit Tier Reference

| Tier | Focus | Session |
|---|---|---|
| 0 | ERC baseline + net existence confirmation | 1 |
| 1 | Cross-sheet hierarchical label integrity (all 22 labels) | 1 |
| 6 | Functional block completeness (component counts per sheet) | 1 |
| 2A | IC pin audit — Sheet 1 (TPS54331, AMS1117, AO4407A) | 2 |
| 2B | IC pin audit — Sheet 2 (ESP32-S3, 74LVC2T45, USB-C) | 2 |
| 2C | IC pin audit — Sheet 3 (CN3704, AO3407A) | 3 |
| 2D | IC pin audit — Sheet 4 (DRV8874×2, AO3400A, TCRT5000L, TSOP38238) | 4 |
| 3 | Power rail trace (every load on +24V, +5V, +3.3V, GND) | 5 |
| 4 | Critical node topology (VCP, C_VG, D_ORING, Q_CHG, D2) | 5 |
| 5 | Value/calculation cross-check (R_SNS, R_EOC, R_FB, R_CC, ADC divider) | 5 |
| 7 | WS7040 PWM input logic level verification | 5 |

---

## Audit Rules — Paste Into Every Session

```
AUDIT RULES (non-negotiable):
1. Flag CRITICAL findings only: failures that prevent operation or destroy hardware.
2. Flag HIGH findings only if fix = single component swap or single value change.
3. Do NOT flag MEDIUM or LOW items. Do not suggest new components.
4. Do NOT re-audit anything marked ✅ CLOSED in the sheet .md files.
5. For each finding: state Tier / Sheet / Ref / Net or Pin / Failure Mode / Fix.
6. Produce a findings table at the end. If zero findings: state "PASS" explicitly.
7. Do not explain the design back to me. Only findings.
```

---

## Session 1 — Structure Audit (Tiers 0, 1, 6)

**Goal:** Confirm ERC baseline, verify all 22 cross-sheet labels are correctly named and directioned, verify component counts match sheet deliverables.

**No datasheets needed.**

### Files to Upload

| File | Type |
|---|---|
| `WCR_V1_Root.kicad_sch` | KiCad schematic |
| `PWR_Rails.kicad_sch` | KiCad schematic |
| `MCU_Peripherals.kicad_sch` | KiCad schematic |
| `Battery_Charger.kicad_sch` | KiCad schematic |
| `Motor_Sensing.kicad_sch` | KiCad schematic |
| `WCR_V1_NETLIST.net` | KiCad netlist export |
| `WCR_Phase4_Session_Starter.md` | Reference |
| `WCR_Phase4_Sheet1_PWR_Rails.md` | Reference |
| `WCR_Phase4_Sheet2_MCU_Core.md` | Reference |
| `WCR_Phase4_Sheet3_Battery_Charger.md` | Reference |
| `WCR_Phase4_Sheet4_Motor_Sensing_DATASHEETS_UPDATED.md` | Reference |

### Session Prompt

```
We are auditing the WCR V1 open-source window cleaning robot schematic before PCB layout.
Read all uploaded files before doing anything.

AUDIT RULES:
1. Flag CRITICAL findings only: failures that prevent operation or destroy hardware.
2. Flag HIGH findings only if fix = single component swap or single value change.
3. Do NOT flag MEDIUM or LOW items. Do not suggest new components.
4. Do NOT re-audit anything marked CLOSED in the sheet .md files.
5. For each finding: state Tier / Sheet / Ref / Net or Pin / Failure Mode / Fix.
6. Produce a findings table at the end. If zero findings: state PASS explicitly.
7. Do not explain the design back to me. Only findings.

Execute the following tiers IN ORDER. Stop after each tier and state its result before proceeding.

TIER 0 — ERC Baseline:
Parse the netlist. Confirm all of the following nets exist by exact name (case-sensitive):
+24V, +5V, +3.3V, GND
And all 22 hierarchical label nets from the cross-sheet index in Session_Starter.md.
Flag any net name from the index that is absent or differs in case.

TIER 1 — Cross-Sheet Hierarchical Label Integrity:
For each of the 22 labels in the Session_Starter.md cross-sheet index:
1. Confirm the label exists in exactly 2 schematic files.
2. Confirm the direction type (Input/Output) on each sheet matches the index.
3. Confirm the label connects to the correct pin/ref on each sheet per the netlist.
Flag any mismatch.

TIER 6 — Functional Block Completeness:
Using the netlist component list, verify the following component counts per sheet:
- Sheet 1 (PWR_Rails): 23 components
- Sheet 2 (MCU_Peripherals): 14 components
- Sheet 3 (Battery_Charger): 17 components
- Sheet 4 (Motor_Sensing): 49 components
Count the actual placed components per sheet from the netlist sheetpath fields.
Flag any sheet where count does not match.

Deliverable: WCR_Phase4_Audit_Session1_Structure.md
Format: one findings table (Tier | Sheet | Ref | Issue | Fix) + PASS/FAIL per tier.
```

---

## Session 2 — IC Pin Audit: Sheets 1 & 2 (Tier 2A, 2B)

**Goal:** Verify every pin of every IC on Sheet 1 and Sheet 2 against datasheets.

**ICs covered:** TPS54331, AMS1117-3.3, AO4407A (P-FET), ESP32-S3-WROOM-1, 74LVC2T45, USB-C J9 (CC resistors).

### Files to Upload

| File | Type |
|---|---|
| `PWR_Rails.kicad_sch` | KiCad schematic |
| `MCU_Peripherals.kicad_sch` | KiCad schematic |
| `WCR_V1_NETLIST.net` | KiCad netlist |
| `WCR_Phase4_Sheet1_PWR_Rails.md` | Reference |
| `WCR_Phase4_Sheet2_MCU_Core.md` | Reference |
| TPS54331 datasheet (PDF) | Datasheet |
| AMS1117-3.3 datasheet (PDF) | Datasheet |
| AO4407A datasheet (PDF) | Datasheet |
| ESP32-S3-WROOM-1 Hardware Design Guide (PDF) | Datasheet |
| 74LVC2T45 datasheet (PDF) | Datasheet |

### Session Prompt

```
We are auditing the WCR V1 schematic — Sheet 1 (PWR_Rails) and Sheet 2 (MCU_Peripherals) IC pin assignments only.
Read all uploaded files before doing anything.

AUDIT RULES:
1. Flag CRITICAL findings only: failures that prevent operation or destroy hardware.
2. Flag HIGH findings only if fix = single component swap or single value change.
3. Do NOT flag MEDIUM or LOW items. Do not suggest new components.
4. Do NOT re-audit anything marked CLOSED in the sheet .md files.
5. For each finding: state Tier / Sheet / Ref / Net or Pin / Failure Mode / Fix.
6. Produce a findings table at the end. If zero findings: state PASS explicitly.
7. Do not explain the design back to me. Only findings.

TIER 2A — Sheet 1 IC Pin Audit:
For each IC listed below, open its datasheet and verify EVERY pin against the netlist.
Cross-reference physical pin number, pin function, and net connected.

U3 — TPS54331 SOIC-8:
- Pin 1 BOOT: must connect to C_BOOT and PH_NODE.
- Pin 2 VIN: must connect to +24V.
- Pin 3 EN: must connect to +24V (always-on).
- Pin 4 SS: must connect to C_SS then GND.
- Pin 5 COMP: must connect to R_COMP then COMP_NODE.
- Pin 6 VSENSE/FB: must connect to FB_NODE (R_FB1 bottom / R_FB2 top junction).
- Pin 7 PH: must connect to PH_NODE (also L1 pin 1 and D2 cathode).
- Pin 8 GND: must connect to GND.
D2 catch diode: Cathode → PH_NODE. Anode → GND. Reversed = IC destroyed at power-on.

U4 — AMS1117-3.3 SOT-223:
- Pin 1 GND → GND.
- Pin 2 OUT → +3.3V.
- Pin 3 IN → +5V.
- TAB → +3.3V (floating TAB = ERC error + thermal path broken).
- C_OUT_LDO: must be tantalum, not ceramic.

Q_PFET — AO4407A SOIC-8:
- Source → +24V_RAW.
- Drain → +24V.
- Gate → PFET_GATE (R_Top / R_Bot divider junction).
- Verify V_GS = −12V is within ±20V abs max.

TIER 2B — Sheet 2 IC Pin Audit:
U1 — ESP32-S3-WROOM-1:
- GPIO0 → R_BOOT → +3.3V (pull-up, boot strap).
- GPIO45 → R_STRAP → GND (locks VDD_SPI = 3.3V).
- GPIO46 → R_ROM → GND (ROM debug disabled).
- EN → R_EN and C_EN RC node.
- GPIO8 → ADC_DIV_NODE (middle of R_ADC_TOP / R_ADC_BOT divider). Must be ADC1 group only.
- GPIO9 → NC flag only, no net connection.
- GPIO19 → USB_DN, GPIO20 → USB_DP.
- GPIO43 (TXD0), GPIO44 (RXD0) → NC flags.
- GPIO35, GPIO36, GPIO37 (PSRAM pins on non-PSRAM variant) → NC flags.

U6 — 74LVC2T45:
- VCCA → +3.3V. VCCB → +5V.
- DIR → GND (LOW = B→A translation). DIR tied to VCCA = wrong direction.
- B1 → ENC_A_5V hierarchical label. B2 → ENC_B_5V hierarchical label.
- A1 → ENC_A_3V3 local label → U1 GPIO4. A2 → ENC_B_3V3 → U1 GPIO5.

J9 — USB-C:
- R_CC1 and R_CC2: must be 5.1 kΩ. 10 kΩ = host never enumerates.
- D+/D− wired to GPIO20/GPIO19. Both A-side and B-side D pins tied together.
- VBUS pins → NC flags only.

Deliverable: WCR_Phase4_Audit_Session2_ICPins_Sh1_Sh2.md
Format: one findings table (Tier | Sheet | Ref | Pin | Issue | Fix) + PASS/FAIL per IC.
```

---

## Session 3 — IC Pin Audit: Sheet 3 (Tier 2C)

**Goal:** Verify every pin of CN3704 and AO3407A against datasheets. Sheet 3 had the most corrections of any sheet — highest risk.

### Files to Upload

| File | Type |
|---|---|
| `Battery_Charger.kicad_sch` | KiCad schematic |
| `WCR_V1_NETLIST.net` | KiCad netlist |
| `WCR_Phase4_Sheet3_Battery_Charger.md` | Reference |
| CN3704 datasheet (PDF) | Datasheet |
| AO3407A datasheet (PDF) | Datasheet |

### Session Prompt

```
We are auditing the WCR V1 schematic — Sheet 3 (Battery_Charger) IC pin assignments only.
Read all uploaded files before doing anything.

AUDIT RULES:
1. Flag CRITICAL findings only: failures that prevent operation or destroy hardware.
2. Flag HIGH findings only if fix = single component swap or single value change.
3. Do NOT flag MEDIUM or LOW items. Do not suggest new components.
4. Do NOT re-audit anything marked CLOSED in the sheet .md files.
5. For each finding: state Tier / Sheet / Ref / Net or Pin / Failure Mode / Fix.
6. Produce a findings table at the end. If zero findings: state PASS explicitly.
7. Do not explain the design back to me. Only findings.

TIER 2C — Sheet 3 IC Pin Audit:
U5 — CN3704 TSSOP-16:
Open the CN3704 datasheet and verify EVERY pin against the netlist. Use physical pin numbers, not function names. Critical pins:
- Pin 1 VG → VG_NODE → C_VG Pin 1. C_VG Pin 2 → +24V (VCC). NOT GND.
- Pin 2 PGND → GND.
- Pin 3 GND → GND.
- Pin 4 CHRG → CHG_STATUS hierarchical label (open-drain output).
- Pin 5 DONE → DONE_STATUS hierarchical label (open-drain output).
- Pin 6 TEMP → NTC_NODE (R_NTC_BIAS + J7 Pin 3).
- Pin 7 EOC → EOC_NODE → R_EOC → GND.
- Pin 8 COM1 → C_COM1 → GND.
- Pin 9 COM2 → R_COM2 → C_COM2 → GND (series RC, NOT parallel).
- Pin 10 TEST → GND direct wire (NOT NC flag).
- Pin 11 COM3 → C_COM3 → GND.
- Pin 12 NC → NC flag (NOT wired to anything).
- Pin 13 CSP → CSP_NODE (high-side Kelvin: inductor output / R_SNS Pin 1).
- Pin 14 BAT → BAT_OUT_NODE (low-side Kelvin: R_SNS Pin 2 / battery+).
- Pin 15 VCC → +24V (single connection, global power symbol).
- Pin 16 DRV → Q_CHG Gate.

Q_CHG — AO3407A SOT-23 (P-channel):
- Pin 1 Gate → CN3704 DRV (Pin 16).
- Pin 2 Source → +24V (P-channel: source = high potential rail).
- Pin 3 Drain → SW_NODE.
Verify this is P-channel, not N-channel. N-channel = charger never switches.

D_ORING — SS54:
- Anode → BAT_OUT_NODE.
- Cathode → +24V.
Reversed = battery short-circuits into 24V rail at every power-on.

Deliverable: WCR_Phase4_Audit_Session3_ICPins_Sh3.md
Format: one findings table (Tier | Sheet | Ref | Pin | Issue | Fix) + PASS/FAIL per IC.
```

---

## Session 4 — IC Pin Audit: Sheet 4 (Tier 2D)

**Goal:** Verify every pin of DRV8874×2, AO3400A, TCRT5000L×3, and TSOP38238 against datasheets.

### Files to Upload

| File | Type |
|---|---|
| `Motor_Sensing.kicad_sch` | KiCad schematic |
| `WCR_V1_NETLIST.net` | KiCad netlist |
| `WCR_Phase4_Sheet4_Motor_Sensing_DATASHEETS_UPDATED.md` | Reference |
| DRV8874 datasheet (PDF) | Datasheet |
| AO3400A datasheet (PDF) | Datasheet |
| TCRT5000L datasheet (PDF) | Datasheet |
| TSOP38238 datasheet (PDF) | Datasheet |

### Session Prompt

```
We are auditing the WCR V1 schematic — Sheet 4 (Motor_Sensing) IC pin assignments only.
Read all uploaded files before doing anything.

AUDIT RULES:
1. Flag CRITICAL findings only: failures that prevent operation or destroy hardware.
2. Flag HIGH findings only if fix = single component swap or single value change.
3. Do NOT flag MEDIUM or LOW items. Do not suggest new components.
4. Do NOT re-audit anything marked CLOSED in the sheet .md files.
5. For each finding: state Tier / Sheet / Ref / Net or Pin / Failure Mode / Fix.
6. Produce a findings table at the end. If zero findings: state PASS explicitly.
7. Do not explain the design back to me. Only findings.

TIER 2D — Sheet 4 IC Pin Audit:

U7 and U8 — DRV8874PWPR HTSSOP-16 (verify both instances):
Open the DRV8874 datasheet and verify EVERY pin for both U7 and U8.
- No VCC pin exists on DRV8874PWPR. If C22 or C26 are placed and connected, flag CRITICAL.
- Pin 5 VREF → GND. If connected to +3.3V, flag CRITICAL (no external VCC to connect to anyway).
- Pin 7 IMODE → GND. If floating (no net, no NC flag), flag CRITICAL.
- Pin 12 VCP → C_23/C_27 Pin 1 (VCP node). C_23/C_27 Pin 2 → +24V. NOT GND.
- Pin 13 CPH → C_CP_A/B Pin 1. Pin 14 CPL → C_CP_A/B Pin 2 (flying charge pump cap = 22nF).
- Pin 16 PMODE → GND (EN/PH control mode).
- Pin 6 IPROPI → GND (current sense unused).
- Pin 9 PGND and Pin 15 GND → both must connect to GND net.
- Pin 17 PAD (thermal pad) → GND net.
- Pin 1 EN_IN1 → PWM_A (U7) / PWM_B (U8) hierarchical label.
- Pin 2 PH_IN2 → DIR_A (U7) / DIR_B (U8) hierarchical label.
- Pin 3 SLEEP_N → nSLEEP_A (U7) / nSLEEP_B (U8) hierarchical label.
- Pin 4 FAULT_N → FAULT_A (U7) / FAULT_B (U8) hierarchical label + 10kΩ pull-up to +3.3V.

Q2 — AO3400A SOT-23 (N-channel, buzzer driver):
- Pin 1 Gate → R36 → BUZZER hierarchical label.
- Pin 2 Source → GND.
- Pin 3 Drain → BZ1 Pin 2 (buzzer negative).
BZ1 Pin 1 → +5V.

OPT1, OPT2, OPT3 — TCRT5000L (verify all three instances):
The device has two "C" labeled pins — collector (phototransistor) and cathode (LED). These are physically distinct.
- LED Anode (A) → R24/R25/R26 → +5V via 1kΩ.
- LED Cathode (lower-right physical pin) → GND.
- Phototransistor Collector (upper-left physical pin) → R27/R28/R29 → +3.3V pull-up → IR_SENS_N hierarchical label.
- Phototransistor Emitter → GND.
If collector and cathode are swapped: pull-up on LED side, sensor output is always logic LOW.

U9 — TSOP38238:
- Pin 1 OUT → IR_RX hierarchical label.
- Pin 2 GND → GND.
- Pin 3 VS → +3.3V.
- C28 (100nF) and C28B (10µF) both in parallel from +3.3V to GND at Pin 3.

Deliverable: WCR_Phase4_Audit_Session4_ICPins_Sh4.md
Format: one findings table (Tier | Sheet | Ref | Pin | Issue | Fix) + PASS/FAIL per IC.
```

---

## Session 5 — Net, Value, Topology & WS7040 Audit (Tiers 3, 4, 5, 7)

**Goal:** Trace every power rail load, verify five critical node topologies, cross-check all failure-critical component values, and confirm WS7040 PWM input logic level compatibility.

### Files to Upload

| File | Type |
|---|---|
| `PWR_Rails.kicad_sch` | KiCad schematic |
| `MCU_Peripherals.kicad_sch` | KiCad schematic |
| `Battery_Charger.kicad_sch` | KiCad schematic |
| `Motor_Sensing.kicad_sch` | KiCad schematic |
| `WCR_V1_NETLIST.net` | KiCad netlist |
| `WCR_Phase4_Session_Starter.md` | Reference |
| `WCR_Phase4_Sheet1_PWR_Rails.md` | Reference |
| `WCR_Phase4_Sheet2_MCU_Core.md` | Reference |
| `WCR_Phase4_Sheet3_Battery_Charger.md` | Reference |
| `WCR_Phase4_Sheet4_Motor_Sensing_DATASHEETS_UPDATED.md` | Reference |
| WS7040 datasheet or spec sheet (PDF) | Datasheet |

### Session Prompt

```
We are auditing the WCR V1 schematic — power rails, critical node topology, component values, and WS7040 compatibility.
Read all uploaded files before doing anything.

AUDIT RULES:
1. Flag CRITICAL findings only: failures that prevent operation or destroy hardware.
2. Flag HIGH findings only if fix = single component swap or single value change.
3. Do NOT flag MEDIUM or LOW items. Do not suggest new components.
4. Do NOT re-audit anything marked CLOSED in the sheet .md files.
5. For each finding: state Tier / Sheet / Ref / Net or Pin / Failure Mode / Fix.
6. Produce a findings table at the end. If zero findings: state PASS explicitly.
7. Do not explain the design back to me. Only findings.

TIER 3 — Power Rail Trace:
Using the netlist, enumerate every component connected to each global power net.
Verify no component is on the wrong rail (e.g., a +3.3V pull-up accidentally on +5V, or a +5V device connected to +3.3V).
Check specifically:
- All IR sensor LED anode resistors (R24/R25/R26) → +5V (not +3.3V). If +3.3V: I_LED = 2mA, detection margin fails.
- All IR sensor collector pull-ups (R27/R28/R29) → +3.3V (not +5V). If +5V: ESP32 GPIO abs max 3.6V exceeded.
- BZ1 Pin 1 → +5V (buzzer rated 3–5V, needs 5V for reliable tone).
- DRV8874 VM pins (U7, U8) → +24V only.
- CN3704 VCC (U5 Pin 15) → +24V only.

TIER 4 — Critical Node Topology:
For each node, verify the connection direction and function — not just that pins are connected, but that they are connected correctly:

Node 1 — VCP bootstrap caps (C_23, C_27):
C_23 / C_27 straddle VCP pin and +24V (VM). Pin 1 → VCP node. Pin 2 → +24V.
Failure if Pin 2 → GND: bootstrap cap is the entire +24V rail; gate drive fails; motors dead.

Node 2 — CN3704 C_VG (C_VG1):
Pin 1 → VG_NODE (Pin 1 of U5). Pin 2 → +24V (VCC, Pin 15 of U5).
Failure if Pin 2 → GND: standard decoupling cap placed instead of required VG-to-VCC bridge; gate drive noisy/fails.

Node 3 — D_ORING (D_ORING1):
Anode → BAT_OUT_NODE. Cathode → +24V.
Failure if reversed: battery permanently short-circuits into 24V rail; F1 trips at every power-on.

Node 4 — Q_CHG source/drain (Q_CHG1, AO3407A P-channel):
Source → +24V. Drain → SW_NODE.
Failure if swapped: P-channel charger MOSFET never switches; no charge current.

Node 5 — D2 catch diode (TPS54331 PH node):
Cathode → PH_NODE. Anode → GND.
Failure if reversed: diode forward-biases during normal operation; PH node shorted to GND through 3A diode; TPS54331 destroyed.

TIER 5 — Value Cross-Check:
Verify the following component values in the netlist against required values. Flag any mismatch:

| Ref | Required Value | Failure if Wrong |
|---|---|---|
| R_SNS1 | 100 mΩ | 10 mΩ → I_CH = 20A → battery destroyed |
| R_EOC1 | 1 kΩ | 47 kΩ → EOC = 39% → battery never charges fully |
| R_FB1 | 105 kΩ | Wrong → 5V rail wrong → all downstream logic |
| R_FB2 | 20 kΩ | Same as above |
| R_CC1, R_CC2 | 5.1 kΩ | 10 kΩ → host never enumerates → no firmware flashing |
| C_CP_A1, C_CP_B1 | 22 nF | Wrong → DRV8874 charge pump fails → high-side FET dead |
| R_30 through R_35 | 180 Ω | Too low → GPIO overcurrent damage |

TIER 7 — WS7040 Blower PWM Logic Level:
The signal PWM_BLOWER routes from ESP32-S3 GPIO18 (3.3V logic) directly to J12 Pin 2. There is no level shifter on this path.
Open the WS7040 driver board datasheet/spec sheet. Find the PWM input pin V_IH specification.
If V_IH > 3.0V: the 3.3V GPIO cannot guarantee a valid logic HIGH → blower does not respond to PWM → motor speed uncontrollable. Flag CRITICAL with fix (add level shift via spare U6 channel or confirm 3.3V-compatible input).
If V_IH ≤ 3.0V: PASS.
If spec is unavailable: flag as UNVERIFIED and note it must be bench-confirmed at Phase 8.

Deliverable: WCR_Phase4_Audit_Session5_NetValueTopology.md
Format: one findings table (Tier | Sheet | Ref | Net/Pin | Issue | Fix) + PASS/FAIL per tier.
```

---

## Final Consolidation — After All 5 Sessions Complete

Collect the five deliverable .md files:
- `WCR_Phase4_Audit_Session1_Structure.md`
- `WCR_Phase4_Audit_Session2_ICPins_Sh1_Sh2.md`
- `WCR_Phase4_Audit_Session3_ICPins_Sh3.md`
- `WCR_Phase4_Audit_Session4_ICPins_Sh4.md`
- `WCR_Phase4_Audit_Session5_NetValueTopology.md`

Open a final consolidation chat. Upload all five. Prompt:

```
Merge the five attached audit deliverables into one file: WCR_Phase4_PrePCB_Audit_Final.md
Format: single master findings table sorted by severity (CRITICAL first, then HIGH).
Columns: Session | Tier | Sheet | Ref | Issue | Fix | Status (OPEN/CLOSED)
After the table: one-line PASS/FAIL verdict per session.
Overall verdict: CLEARED FOR PHASE 5 or CORRECTIONS REQUIRED.
Do not add any new findings. Merge only.
```

**Phase 5 entry criterion: every CRITICAL finding is CLOSED. Zero open CRITICAL items.**

---

*Document: WCR_Phase4_PrePCB_Audit_Plan.md*
*Revision: 2026-05-22*
*Status: Ready for execution*
