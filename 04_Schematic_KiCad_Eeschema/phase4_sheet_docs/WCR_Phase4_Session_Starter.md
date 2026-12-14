# WCR Phase 4 — Session Starter
**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Reference Unit:** Chovery CL-1
**KiCad Version:** 8
**Document Purpose:** Upload this at the start of every Sheet session alongside `WCR_Project_Gameplan_SCOPE.md` and `WCR_Phase3_FullBOM.md`.
**Revision:** 2026-05-20 Rev C — Sheet 3 complete: CHG_STATUS/DONE_STATUS added to cross-sheet index; A14–A18 added to open actions; AO3407A pin assignment confirmed.

---

## Opening Prompt — Paste This Every New Sheet Session

```
We are working on the Open-Source WCR project. Phase 4 — Schematic Capture (KiCad 8).
Read all three attached .md files before doing anything.
Rules: match reference complexity (~40 parts), one audit pass per phase, no new components
without a named failure mode, default to what the reference unit does.
Current session target: SHEET [X] — [SHEET NAME].
Provide pin-to-pin netlist and KiCad 8 instructions only. Do not audit previous sheets.
Format: Component Placement List → Netlist grouped by sub-circuit → Hierarchical Labels → KiCad 8 Notes.
At the end of the session, produce a WCR_Phase4_Sheet[X]_[NAME].md deliverable.
Do not move to the next sheet until I confirm this sheet is ERC clean.
```

---

## Sheet Architecture (Locked)

| Sheet | File Name | Functional Block |
|---|---|---|
| ROOT | `WCR_V1_Root.kicad_sch` | Navigation only — 4× sheet symbols + PWR_FLAGs |
| 1 | `PWR_Rails.kicad_sch` | 24V protection + TPS54331 Buck + AMS1117 LDO |
| 2 | `MCU_Core.kicad_sch` | ESP32-S3 + USB-C + V_ADAPTER_SENSE ADC divider + 74LVC2T45 level shifter |
| 3 | `Battery_Charger.kicad_sch` | CN3704 + AO3407A P-FET + L_CHG + charger passives + D_ORING + J7 battery connector |
| 4 | `Motor_Sensing.kicad_sch` | DRV8874 ×2 + motor passives + JST connectors + IR sensors + TSOP + LEDs + Buzzer |

---

## Global Net Name Convention (Case-Sensitive in KiCad 8)

| Net | Type | Origin | Notes |
|---|---|---|---|
| `+24V` | Global Power Symbol | Sheet 1 | Post P-FET protected bus |
| `+5V` | Global Power Symbol | Sheet 1 | TPS54331 output |
| `+3.3V` | Global Power Symbol | Sheet 1 | AMS1117 output — use `+3.3V` not `+3V3` |
| `GND` | Global Power Symbol | Sheet 1 | Single ground domain |
| `+24V_RAW` | Local Net Label | Sheet 1 only | Pre-fuse/FET — never leaves Sheet 1 |

---

## GPIO Assignment Map — U1 ESP32-S3-WROOM-1

| GPIO | Net Label | Direction | Destination |
|---|---|---|---|
| GPIO0 | *(local — R_BOOT pull-up)* | Input strap | Sheet 2 local |
| GPIO1 | `IR_SENS_1` | Input | Sheet 4 — TCRT5000L #1 |
| GPIO2 | `IR_SENS_2` | Input | Sheet 4 — TCRT5000L #2 |
| GPIO3 | `IR_SENS_3` | Input | Sheet 4 — TCRT5000L #3 |
| GPIO4 | *(local wire — U6 A1)* | Input | Sheet 2 local |
| GPIO5 | *(local wire — U6 A2)* | Input | Sheet 2 local |
| GPIO8 | `V_ADAPTER_SENSE` | Input (ADC1_CH7) | Sheet 2 local — R_ADC_TOP/R_ADC_BOT from +24V |
| GPIO9 | *(NC — free pin)* | — | Sheet 2 local — NC flag only |
| GPIO10 | `PWM_A` | Output | Sheet 4 — DRV8874_A IN1 |
| GPIO11 | `DIR_A` | Output | Sheet 4 — DRV8874_A IN2 |
| GPIO12 | `PWM_B` | Output | Sheet 4 — DRV8874_B IN1 |
| GPIO13 | `DIR_B` | Output | Sheet 4 — DRV8874_B IN2 |
| GPIO14 | `FAULT_A` | Input | Sheet 4 — DRV8874_A FAULT |
| GPIO15 | `FAULT_B` | Input | Sheet 4 — DRV8874_B FAULT |
| GPIO16 | `nSLEEP_A` | Output | Sheet 4 — DRV8874_A nSLEEP |
| GPIO17 | `nSLEEP_B` | Output | Sheet 4 — DRV8874_B nSLEEP |
| GPIO18 | `PWM_BLOWER` | Output | Sheet 4 — WS7040 blower |
| GPIO19 | `USB_DN` | Bidirectional | Sheet 2 local — J9 D− |
| GPIO20 | `USB_DP` | Bidirectional | Sheet 2 local — J9 D+ |
| GPIO21 | `IR_RX` | Input | Sheet 4 — TSOP38238 |
| GPIO38 | `LED_RED` | Output | Sheet 4 |
| GPIO39 | `LED_ORG` | Output | Sheet 4 |
| GPIO40 | `LED_GRN` | Output | Sheet 4 |
| GPIO41 | `LED_BLU` | Output | Sheet 4 |
| GPIO42 | `BUZZER` | Output | Sheet 4 |

> **GPIO8:** ADC1_CH7. V_ADAPTER_SENSE divider: R_ADC_TOP 100kΩ, R_ADC_BOT 10kΩ. V_ADC = 2.18V at 24V adapter, 1.30V battery-only. Threshold: <1.636V for >50ms → descent. Firmware: ADC_ATTEN_DB_11.
> **GPIO9:** NC. Previously I²C SCL. Bus removed with CN3704 swap.

---

## Cross-Sheet Signal Index

Every hierarchical label must appear on exactly two sheets. Names are case-sensitive.

| Label | From Sheet | To Sheet |
|---|---|---|
| `ENC_A_5V` | 4 (Motor A Hall) | 2 (U6 B1) |
| `ENC_B_5V` | 4 (Motor B Hall) | 2 (U6 B2) |
| `PWM_A` | 2 (GPIO10) | 4 (DRV8874_A IN1) |
| `DIR_A` | 2 (GPIO11) | 4 (DRV8874_A IN2) |
| `PWM_B` | 2 (GPIO12) | 4 (DRV8874_B IN1) |
| `DIR_B` | 2 (GPIO13) | 4 (DRV8874_B IN2) |
| `FAULT_A` | 4 (DRV8874_A) | 2 (GPIO14) |
| `FAULT_B` | 4 (DRV8874_B) | 2 (GPIO15) |
| `nSLEEP_A` | 2 (GPIO16) | 4 (DRV8874_A) |
| `nSLEEP_B` | 2 (GPIO17) | 4 (DRV8874_B) |
| `PWM_BLOWER` | 2 (GPIO18) | 4 (WS7040 J3) |
| `IR_RX` | 4 (TSOP38238) | 2 (GPIO21) |
| `LED_RED` | 2 (GPIO38) | 4 (LED1) |
| `LED_ORG` | 2 (GPIO39) | 4 (LED2) |
| `LED_GRN` | 2 (GPIO40) | 4 (LED3) |
| `LED_BLU` | 2 (GPIO41) | 4 (LED4) |
| `BUZZER` | 2 (GPIO42) | 4 (Q_BUZ base) |
| `IR_SENS_1` | 4 (TCRT5000L #1) | 2 (GPIO1) |
| `IR_SENS_2` | 4 (TCRT5000L #2) | 2 (GPIO2) |
| `IR_SENS_3` | 4 (TCRT5000L #3) | 2 (GPIO3) |
| `CHG_STATUS` | 3 (CN3704 CHRG pin) | 4 (red LED indicator — charging) |
| `DONE_STATUS` | 3 (CN3704 DONE pin) | 4 (green LED indicator — charge complete) |

> I²C_SDA and I²C_SCL removed — CN3704 has no I²C. GPIO8/GPIO9 reassigned/NC.
> CHG_STATUS and DONE_STATUS: open-drain outputs from CN3704, sink 7–18mA. On Sheet 4: +3.3V → LED → 180Ω → hierarchical label input. I_LED = 7.2mA ✓

---

## Open Actions for Phase 4

| # | Action | Severity | Sheet |
|---|---|---|---|
| A1 | P-FET gate divider: R_top/R_bot 10kΩ, Vgs = −12V. | ✅ DONE | 1 |
| A2 | DRV8874 C_VCP: net is VCP→VM pin, not VCP→GND. | CRITICAL | 4 |
| A3 | 74LVC2T45 DIR: tied to GND, not floating or VCCA. | ✅ DONE | 2 |
| A4 | CN3704 R_SNS Kelvin: CSP→high-side pad, BAT→low-side pad. 100mΩ confirmed. | ✅ DONE | 3 |
| A5 | D_ORING SS54: Cathode→+24V, Anode→BAT+. Direction confirmed. | ✅ DONE | 3 |
| A6 | TPS54331: run TI WEBENCH (Vin=24V, Vout=5V, L=15µH, Cout=94µF). Update R_COMP/C_COMP if >2× deviation. | MEDIUM | 1 |
| A8 | L_CHG sourcing: SRR1260-4R7Y (4.4A Isat) acceptable for V1 at 2A charge. Confirm Phase 6. | LOW | Phase 6 |
| A9 | CN3704 SW node transient: scope at first power-on. If V_pk > 30V, swap Q_CHG to 40V+ P-FET. | HIGH (verify) | Phase 8 bench |
| A10 | V_ADAPTER_SENSE ADC divider on Sheet 2. GPIO8 = ADC1_CH7. | ✅ DONE | 2 |
| A14 | Q_BUZ decision: if AO3400A not used on Sheet 4, remove from BOM → unique count 45→44. | LOW | Sheet 4 |
| A15 | CN3704 TSSOP-16 physical pin numbers unconfirmed — datasheet pp.1–3 blank in both uploaded PDFs. Download fresh from consonance-elec.com. **Do not wire U5 until confirmed.** | **HIGH** | Before KiCad Sheet 3 entry |
| A16 | R_SNS Kelvin routing: CSP+BAT as differential pair to resistor pads. No shared vias. Phase 5 constraint. | MEDIUM | Phase 5 |
| A17 | Sheet 4: CHG_STATUS + DONE_STATUS LED circuits. +3.3V→LED(red/green)→180Ω→label input. 0 new unique values. | MEDIUM | Sheet 4 |
| A18 | L_CHG ripple: peak = 3.78A vs Isat = 4.4A (1.16× margin). Bench-verify Phase 8. | MEDIUM | Phase 8 |

> A7 REMOVED — TVS/BQ25713 note. Not applicable; CN3704 Vin abs max 30V > SMBJ24A clamp ≤29.6V.
> A11, A12, A13 CLOSED/DELETED in Sheet 2 session.

---

## BOM Delta — Changes Made During Phase 4

| Ref | Part | Value | Package | Reason | Sheet |
|---|---|---|---|---|---|
| D2 | SS34 Schottky catch diode | 40V / 3A | SMA | TPS54331 non-sync buck — without D2, PH rings to −18.8V, destroys U3 | 1 |
| R_ADC_TOP | Adapter-sense divider top | 100 kΩ / 1% | 0603 | V_ADAPTER_SENSE: 24V → 2.18V for ADC1_CH7. From R_COMP pool. | 2 |
| R_ADC_BOT | Adapter-sense divider bottom | 10 kΩ / 1% | 0603 | Lower leg of divider. From 10 kΩ pool. | 2 |
| Q_CHG | AO3407A P-ch MOSFET | −30V/−4.3A/SOT-23 | SOT-23 | CN3704 requires P-channel. AO3400A (N-ch) never turns on. +1 if AO3400A removed. | 3 |
| C_COM1 | Loop compensation | 470 pF / 50V / X7R | 0603 | CN3704 COM1 compensation — datasheet-required, not optional. +1 unique. | 3 |
| R_COM2 | Loop compensation series R | 120 Ω / 1% | 0603 | CN3704 COM2 compensation — series with C_COM2. +1 unique. | 3 |
| C_COM2 | Loop compensation series C | 220 nF / 50V / X7R | 0603 | CN3704 COM2 compensation — series with R_COM2. +1 unique. | 3 |
| C_COM3 | Loop compensation | 100 nF / 50V / X7R | 0603 | CN3704 COM3 compensation. From 100 nF pool. | 3 |
| R_BLEED_CHG | VCC bleed resistor | 20 kΩ / 1% | 0603 | Prevents sleep-mode erratic behaviour. Datasheet p.10. From 20 kΩ pool. | 3 |
| R_SNS | Current sense resistor | 100 mΩ / 0.5W | 1206 | Corrected from 10mΩ (10mΩ → 20A charge). 100mΩ → 2A. Same unique slot. | 3 |
| R_EOC | EOC programming | 1 kΩ / 1% | 0603 | Corrected from 47kΩ. 1kΩ → 9.81% EOC ≈ C/10. 47kΩ removed (−1 unique). | 3 |

> ~~R_I2C_SDA~~ and ~~R_I2C_SCL~~ deleted. I²C bus removed.
> ~~C_BOOT_CHG~~ deleted. No BOOT pin on CN3704.

> **Unique component values: 45** (42 base + 1 C_COM1 + 1 R_COM2 + 1 C_COM2 + 1 AO3407A −1 R_EOC 47kΩ). Within 32–48 guardrail. ✅

---

## KiCad 8 Global Rules

1. Net names are case-sensitive. Use exact names from tables above.
2. `PWR_FLAG` on every power net with no driving source. Minimum: `+24V` and `GND` on Sheet 1.
3. Hierarchical labels: name, case, and direction type must match on both sheets.
4. No-connect flags (`Q`) on every unused IC pin.
5. Run `Inspect → Electrical Rules Checker` after every sheet. Target: 0 errors, 0 warnings.
6. Run `Inspect → Net Inspector` after Sheet 1 to verify net names.

---

## End-of-Session Deliverable Format

`WCR_Phase4_Sheet[X]_[SHEETNAME].md` — collect all four, run one audit pass, combine into `WCR_Phase4_Final.md`.

---

*Document: WCR_Phase4_Session_Starter.md*
*Revision: Rev C 2026-05-20 — Sheet 3 complete; CHG_STATUS/DONE_STATUS added; A14–A18 added; AO3407A pinout confirmed*
