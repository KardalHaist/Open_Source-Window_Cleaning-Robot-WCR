# WCR Phase 4 — Sheet 2: MCU_Core
**File:** `MCU_Core.kicad_sch`
**Functional Block:** ESP32-S3-WROOM-1 + EN/BOOT Reset Network + Strapping Pulls + V_ADAPTER_SENSE ADC Divider + 74LVC2T45 Level Shifter + USB-C Receptacle
**BOM Groups Covered:** Group 1 (U1, U6), Group 7 (R_EN, R_BOOT, R_ADC_TOP, R_ADC_BOT, C_EN, C_74LVC_A, C_74LVC_B), Group 9 (J9, R_CC1, R_CC2)
**ERC Status:** ⬜ Deferred — hierarchical label pair errors expected until Sheets 3 & 4 are complete. Known in-sheet wiring: 0 errors. Return to this sheet for full ERC pass after Sheet 4 is captured.
**Revision:** 2026-05-20 — I²C bus removed (BQ25713 → CN3704 swap); GPIO8 reassigned to V_ADAPTER_SENSE ADC; GPIO9 NC'd; A13 closed/deleted.

---

## Components Placed

| Ref | Description | Value / Part | Package | BOM Line |
|---|---|---|---|---|
| U1 | ESP32-S3-WROOM-1 Microcontroller | Xtensa LX7, 240 MHz, 4 MB flash, WiFi/BLE | Castellated module 18×25.5 mm | Line 1 |
| C_EN | ESP32 EN pin power-on delay cap | 1 µF / 10V / X7R | 0603 | Line 47 |
| R_EN | ESP32 EN pin pull-up | 10 kΩ / 1% | 0603 | Line 48 |
| R_BOOT | GPIO0 BOOT strap pull-up | 10 kΩ / 1% | 0603 | Line 49 |
| R_STRAP | GPIO45 VDD_SPI strap pull-down | 10 kΩ / 1% | 0603 | A12 — from 10 kΩ pool |
| R_ROM | GPIO46 ROM debug strap pull-down | 10 kΩ / 1% | 0603 | A12 — from 10 kΩ pool |
| R_ADC_TOP | +24V adapter-sense divider top | 100 kΩ / 1% | 0603 | Phase 4 add — from R_COMP pool (100 kΩ) |
| R_ADC_BOT | +24V adapter-sense divider bottom | 10 kΩ / 1% | 0603 | Phase 4 add — from 10 kΩ pool |
| U6 | 74LVC2T45 Level Shifter | VCCA = 3.3V / VCCB = 5V, B→A direction | SOIC-8 (74LVC2T45DC) | Line 6 |
| C_74LVC_A | U6 VCCA bypass | 100 nF / 50V / X7R | 0603 | Line 43 |
| C_74LVC_B | U6 VCCB bypass | 100 nF / 50V / X7R | 0603 | Line 44 |
| J9 | USB-C receptacle | 16-pin SMD, USB 2.0 OTG | USB-C SMD receptacle | Line 60 |
| R_CC1 | USB-C CC1 pull-down | **5.1 kΩ / 1%** | 0603 | Line 61 |
| R_CC2 | USB-C CC2 pull-down | **5.1 kΩ / 1%** | 0603 | Line 61 |

**Sheet 2 component count: 14**
*(R_I2C_SDA and R_I2C_SCL deleted — no I²C devices on bus. R_ADC_TOP and R_ADC_BOT added — adapter-loss ADC sense. Net count unchanged.)*

> ⚠️ **Footprint assignment deferred.** Passive 0603 footprints (R, C) will be assigned in a dedicated back-annotation pass before Phase 5 layout. All nets and values are finalized. This does not affect ERC.

---

## BOM Delta — Changes Made During Sheet 2 Session

| Ref | Part | Value | Package | Reason | Sheet |
|---|---|---|---|---|---|
| R_STRAP | Pull-down — GPIO45 VDD_SPI strap | 10 kΩ / 1% | 0603 | GPIO45 floating → undefined VDD_SPI → non-deterministic flash on cold start. Pull-down locks VDD_SPI = 3.3V. From 10 kΩ pool — 0 new unique values. | 2 |
| R_ROM | Pull-down — GPIO46 ROM serial debug | 10 kΩ / 1% | 0603 | Explicit pull-down eliminates floating state on production boards. From 10 kΩ pool — 0 new unique values. | 2 |
| ~~R_I2C_SDA~~ | ~~I²C SDA pull-up~~ | ~~10 kΩ / 1%~~ | ~~0603~~ | **DELETED** — BQ25713 swapped for CN3704. CN3704 has no I²C. Bus removed. GPIO8 freed and reassigned. | 2 |
| ~~R_I2C_SCL~~ | ~~I²C SCL pull-up~~ | ~~10 kΩ / 1%~~ | ~~0603~~ | **DELETED** — same reason. GPIO9 freed and NC'd. | 2 |
| R_ADC_TOP | +24V adapter-sense divider top | 100 kΩ / 1% | 0603 | Adapter-loss detection ADC input. V_ADC = 2.18V at 24V rail, 1.30V in battery-only mode. From R_COMP pool — 0 new unique values. | 2 |
| R_ADC_BOT | +24V adapter-sense divider bottom | 10 kΩ / 1% | 0603 | Lower leg of voltage divider. From 10 kΩ pool — 0 new unique values. | 2 |

> Unique component values: **42** (unchanged — R_ADC_TOP and R_ADC_BOT draw from existing 100 kΩ and 10 kΩ pools). Within 32–48 guardrail. ✅

---

## Audit Corrections Applied This Session

| Finding | Issue | Correction Applied |
|---|---|---|
| F1 — CRITICAL | R_CC1 / R_CC2 placed as 10 kΩ — wrong USB-C Rd value. 10 kΩ = Ra (powered accessory), host will not enumerate. | Changed to **5.1 kΩ** per USB-C §4.5.1.3 Table 4-25. |
| F2 — HIGH | ENC_A_5V / ENC_B_5V hierarchical label shape unclear. | Confirmed **Input** type. Signals enter Sheet 2 from Sheet 4. |
| F3 — HIGH | FAULT_A / FAULT_B hierarchical label shape. | Confirmed **Input** type. PWM_A, DIR_A, PWM_B, DIR_B, nSLEEP_A, nSLEEP_B, PWM_BLOWER confirmed **Output** type. |
| F4 — MEDIUM | R_I2C_SDA**1** / R_I2C_SCL**1** — KiCad auto-annotation artifact. | Moot — both components deleted in this revision. |
| F5 — MEDIUM | TXDO (GPIO43) / RXDD (GPIO44) NC flag status. | Both confirmed with explicit **NC flags** (`Q`). Not connected to any net. |
| F6 — MEDIUM | GPIO45 and GPIO46 strapping pins — floating risk. | R_STRAP (GPIO45 → GND) and R_ROM (GPIO46 → GND) added. Both 10 kΩ. |

---

## Netlist — Sub-Circuit A: U1 Power and Strapping

```
; ── Power rails ──────────────────────────────────────────────
U1 Pin 3V3          →  +3.3V     [global power symbol]
U1 Pin GND          →  GND       [global power symbol]
; All GND castellated pads on module short together in footprint.
; All must tie to GND net.

; ── EN reset network ─────────────────────────────────────────
; τ = R_EN × C_EN = 10 kΩ × 1 µF = 10 ms
; Guarantees VSUP(3.3V) is stable before EN asserts.
; Meets Espressif ESP32-S3 HW Guide §4.2 ≥10 ms hold requirement.
U1 Pin EN           →  EN_RC_NODE
R_EN Pin 1          →  +3.3V
R_EN Pin 2          →  EN_RC_NODE
C_EN Pin 1          →  EN_RC_NODE
C_EN Pin 2          →  GND

; ── GPIO0 BOOT strap ─────────────────────────────────────────
; Pull-up holds GPIO0 HIGH at power-on → normal execution.
; To enter download mode: assert GPIO0 LOW (short to GND), toggle EN.
; No hardware BOOT button in V1 — manual short required.
U1 Pin GPIO0        →  BOOT_NODE
R_BOOT Pin 1        →  +3.3V
R_BOOT Pin 2        →  BOOT_NODE

; ── GPIO45 VDD_SPI strap ─────────────────────────────────────
; GPIO45 LOW at reset → VDD_SPI = VDD3P3_CPU (3.3V). Correct.
; GPIO45 HIGH at reset → VDD_SPI = 1.8V — flash reads fail silently.
; Pull-down to GND eliminates cold-start ambiguity.
U1 Pin GPIO45       →  STRAP45_NODE
R_STRAP Pin 1       →  STRAP45_NODE
R_STRAP Pin 2       →  GND

; ── GPIO46 ROM debug strap ───────────────────────────────────
; GPIO46 LOW at reset → ROM serial debug disabled (default, V1 OK).
; Explicit pull-down prevents floating state on production boards.
U1 Pin GPIO46       →  STRAP46_NODE
R_ROM Pin 1         →  STRAP46_NODE
R_ROM Pin 2         →  GND
```

---

## Netlist — Sub-Circuit B: GPIO Signal Assignments

```
; ── IR edge sensor inputs (Sheet 4 → Sheet 2) ────────────────
U1 Pin GPIO1        →  IR_SENS_1   [hierarchical label — Input]
U1 Pin GPIO2        →  IR_SENS_2   [hierarchical label — Input]
U1 Pin GPIO3        →  IR_SENS_3   [hierarchical label — Input]

; ── Hall encoder inputs via U6 (Sheet 2 local) ───────────────
U1 Pin GPIO4        →  ENC_A_3V3   [local net label]
U1 Pin GPIO5        →  ENC_B_3V3   [local net label]

; ── GPIO8 — V_ADAPTER_SENSE ADC input (Sheet 2 local) ────────
; See Sub-Circuit E for resistor divider.
; ADC1_CH7 — use ADC1 only (ADC2 conflicts with WiFi radio).
; Firmware: adc1_config_channel_atten(ADC1_CH7, ADC_ATTEN_DB_11)
; ⚠️ DEFAULT ADC_ATTEN_DB_0 only covers 0–0.8V — will rail at 2.18V input. Must configure 11 dB.
U1 Pin GPIO8        →  ADC_DIV_NODE  [local net label — see Sub-Circuit E]

; ── GPIO9 — No Connect ───────────────────────────────────────
; Previously I²C SCL. Bus removed (CN3704 swap). Pin freed.
; No assignment in V1. Apply NC flag (Q key).
U1 Pin GPIO9        →  NC

; ── Motor driver control (Sheet 2 → Sheet 4) ─────────────────
U1 Pin GPIO10       →  PWM_A       [hierarchical label — Output]
U1 Pin GPIO11       →  DIR_A       [hierarchical label — Output]
U1 Pin GPIO12       →  PWM_B       [hierarchical label — Output]
U1 Pin GPIO13       →  DIR_B       [hierarchical label — Output]

; ── Motor driver fault + sleep ────────────────────────────────
U1 Pin GPIO14       →  FAULT_A     [hierarchical label — Input]
U1 Pin GPIO15       →  FAULT_B     [hierarchical label — Input]
U1 Pin GPIO16       →  nSLEEP_A    [hierarchical label — Output]
U1 Pin GPIO17       →  nSLEEP_B    [hierarchical label — Output]

; ── Blower control (Sheet 2 → Sheet 4) ───────────────────────
U1 Pin GPIO18       →  PWM_BLOWER  [hierarchical label — Output]

; ── USB (Sheet 2 local — J9 only) ────────────────────────────
U1 Pin GPIO19       →  USB_DN      [local net label]
U1 Pin GPIO20       →  USB_DP      [local net label]

; ── IR remote receiver (Sheet 4 → Sheet 2) ───────────────────
U1 Pin GPIO21       →  IR_RX       [hierarchical label — Input]

; ── Status LEDs (Sheet 2 → Sheet 4) ──────────────────────────
U1 Pin GPIO38       →  LED_RED     [hierarchical label — Output]
U1 Pin GPIO39       →  LED_ORG     [hierarchical label — Output]
U1 Pin GPIO40       →  LED_GRN     [hierarchical label — Output]
U1 Pin GPIO41       →  LED_BLU     [hierarchical label — Output]

; ── Buzzer (Sheet 2 → Sheet 4) ───────────────────────────────
U1 Pin GPIO42       →  BUZZER      [hierarchical label — Output]

; ── No-connect flags (NC) — all unused pins ──────────────────
; Apply 'Q' to each:
U1 Pin GPIO6        →  NC
U1 Pin GPIO7        →  NC
U1 Pin GPIO9        →  NC   [formerly I²C SCL — bus removed]
U1 Pin GPIO33       →  NC
U1 Pin GPIO34       →  NC
U1 Pin GPIO35       →  NC   [PSRAM pin — module variant has no PSRAM]
U1 Pin GPIO36       →  NC   [PSRAM pin]
U1 Pin GPIO37       →  NC   [PSRAM pin]
U1 Pin GPIO43       →  NC   [TXD0 — no UART in V1]
U1 Pin GPIO44       →  NC   [RXD0 — no UART in V1]
```

---

## Netlist — Sub-Circuit C: 74LVC2T45 Level Shifter

```
; U6 74LVC2T45DC SOIC-8
; Direction: B→A (5V Hall encoder side → 3.3V ESP32 side)
; VCCA = +3.3V (A-side supply), VCCB = +5V (B-side supply)
; DIR = GND (LOW) → B→A translation selected
; ⚠️ A3 RESOLVED: DIR tied to GND, NOT to VCCA.
;    Tying DIR HIGH (VCCA) selects A→B, which inverts direction — encoders become outputs. Wrong.

U6 Pin VCCA         →  +3.3V       [global power symbol]
U6 Pin VCCB         →  +5V         [global power symbol]
U6 Pin GND          →  GND         [global power symbol]
U6 Pin DIR          →  GND         [tied directly — not a pull-down, direct connection]

; B-side (5V): connects to Hall encoder signals from Sheet 4
U6 Pin B1           →  ENC_A_5V    [hierarchical label — Input, from Sheet 4]
U6 Pin B2           →  ENC_B_5V    [hierarchical label — Input, from Sheet 4]

; A-side (3.3V): connects to ESP32 GPIO4, GPIO5
U6 Pin A1           →  ENC_A_3V3   [local net label → U1 GPIO4]
U6 Pin A2           →  ENC_B_3V3   [local net label → U1 GPIO5]

; Bypass caps — one per supply rail, placed as close to IC pins as possible
C_74LVC_A Pin 1     →  +3.3V
C_74LVC_A Pin 2     →  GND
C_74LVC_B Pin 1     →  +5V
C_74LVC_B Pin 2     →  GND
```

---

## Netlist — Sub-Circuit D: USB-C Receptacle J9

```
; J9 USB-C SMD receptacle — 16-pin, USB 2.0 only
; VBUS intentionally NC — board powered from J8 (24V barrel) during programming.
; Host applies VBUS passively via CC pull-down detection.

; CC pull-downs — UFP sink identification
; Rd = 5.1 kΩ per USB-C spec Table 4-25 §4.5.1.3
; Wrong value (e.g. 10 kΩ = Ra) → host does not apply VBUS → no enumeration, no flash
J9 Pin CC1          →  CC1_NODE
J9 Pin CC2          →  CC2_NODE
R_CC1 Pin 1         →  CC1_NODE
R_CC1 Pin 2         →  GND
R_CC2 Pin 1         →  CC2_NODE
R_CC2 Pin 2         →  GND

; USB 2.0 data — ESP32-S3 internal USB PHY
J9 Pin D+ (A6/B6)   →  USB_DP      [local net — both sides tied]
J9 Pin D− (A7/B7)   →  USB_DN      [local net — both sides tied]
USB_DP              →  U1 Pin GPIO20
USB_DN              →  U1 Pin GPIO19

; Ground and shield
J9 Pin GND          →  GND
J9 Pin SHIELD       →  GND

; VBUS — no-connect flags (all instances)
J9 Pin VBUS (A4/B4) →  NC

; SuperSpeed and SBU — no-connect flags
; J9 Pins: TX1+, TX1−, RX1+, RX1−, TX2+, TX2−, RX2+, RX2−
; J9 Pin SBU1, J9 Pin SBU2 → NC
```

---

## Netlist — Sub-Circuit E: V_ADAPTER_SENSE Resistor Divider

```
; Purpose: detect 24V adapter loss event for firmware-triggered emergency descent.
; When adapter is present:  +24V rail = 24V → V_ADC = 24 × (10k/110k) = 2.18V
; When adapter is lost:     +24V rail fed by battery via D_ORING at ~14.3V
;                           → V_ADC = 14.3 × (10k/110k) = 1.30V
; Firmware threshold: ADC reading < equivalent of 18V on rail
;   → 18 × (10k/110k) = 1.636V → initiate descent if sustained >50 ms
;
; ⚠️ ADC CONFIGURATION REQUIRED (Phase 7):
;   adc1_config_channel_atten(ADC1_CH7, ADC_ATTEN_DB_11)
;   Default ADC_ATTEN_DB_0 covers only 0–0.8V — will saturate at 2.18V input.
;
; Source impedance check: 100k ∥ 10k = 9.09 kΩ
;   t_settle = 12 × (9.09 kΩ × 5 pF) = 545 ns — negligible at ADC sample rates. ✅
; ADC loading: Z_in_ADC > 1 MΩ → effective R2 = 10k ∥ 1M = 9.9 kΩ → 0.97% error. ✅
;
; GPIO8 = ADC1_CH7 — ADC1 only. ADC2 (GPIO11–GPIO20) conflicts with WiFi. DO NOT move to ADC2.

R_ADC_TOP Pin 1     →  +24V         [global power symbol]
R_ADC_TOP Pin 2     →  ADC_DIV_NODE [local net label]
R_ADC_BOT Pin 1     →  ADC_DIV_NODE
R_ADC_BOT Pin 2     →  GND
U1 Pin GPIO8        →  ADC_DIV_NODE
```

---

## Local Net Labels (Sheet 2 Only)

| Label | Between |
|---|---|
| `EN_RC_NODE` | U1 EN pin, R_EN Pin 2, C_EN Pin 1 |
| `BOOT_NODE` | U1 GPIO0, R_BOOT Pin 2 |
| `STRAP45_NODE` | U1 GPIO45, R_STRAP Pin 1 |
| `STRAP46_NODE` | U1 GPIO46, R_ROM Pin 1 |
| `ADC_DIV_NODE` | R_ADC_TOP Pin 2, R_ADC_BOT Pin 1, U1 GPIO8 |
| `ENC_A_3V3` | U6 A1, U1 GPIO4 |
| `ENC_B_3V3` | U6 A2, U1 GPIO5 |
| `USB_DP` | U1 GPIO20, J9 D+ (A6 and B6 tied) |
| `USB_DN` | U1 GPIO19, J9 D− (A7 and B7 tied) |
| `CC1_NODE` | J9 CC1, R_CC1 Pin 1 |
| `CC2_NODE` | J9 CC2, R_CC2 Pin 1 |

---

## Hierarchical Labels — Imports and Exports

All arrow-type symbols in KiCad 8. Names case-sensitive. Direction must match on both sheets.

### Imports to Sheet 2 (Input type — arrow points into sheet)

| Label | Source Sheet | Destination on Sheet 2 |
|---|---|---|
| `ENC_A_5V` | Sheet 4 — Motor A Hall encoder | U6 Pin B1 |
| `ENC_B_5V` | Sheet 4 — Motor B Hall encoder | U6 Pin B2 |
| `FAULT_A` | Sheet 4 — DRV8874_A FAULT pin | U1 GPIO14 |
| `FAULT_B` | Sheet 4 — DRV8874_B FAULT pin | U1 GPIO15 |
| `IR_RX` | Sheet 4 — TSOP38238 output | U1 GPIO21 |
| `IR_SENS_1` | Sheet 4 — TCRT5000L #1 | U1 GPIO1 |
| `IR_SENS_2` | Sheet 4 — TCRT5000L #2 | U1 GPIO2 |
| `IR_SENS_3` | Sheet 4 — TCRT5000L #3 | U1 GPIO3 |

### Exports from Sheet 2 (Output type — arrow points out of sheet)

| Label | Driven by on Sheet 2 | Destination Sheet |
|---|---|---|
| `PWM_A` | U1 GPIO10 | Sheet 4 — DRV8874_A IN1 |
| `DIR_A` | U1 GPIO11 | Sheet 4 — DRV8874_A IN2 |
| `PWM_B` | U1 GPIO12 | Sheet 4 — DRV8874_B IN1 |
| `DIR_B` | U1 GPIO13 | Sheet 4 — DRV8874_B IN2 |
| `nSLEEP_A` | U1 GPIO16 | Sheet 4 — DRV8874_A nSLEEP |
| `nSLEEP_B` | U1 GPIO17 | Sheet 4 — DRV8874_B nSLEEP |
| `PWM_BLOWER` | U1 GPIO18 | Sheet 4 — WS7040 J3 |
| `LED_RED` | U1 GPIO38 | Sheet 4 — LED1 |
| `LED_ORG` | U1 GPIO39 | Sheet 4 — LED2 |
| `LED_GRN` | U1 GPIO40 | Sheet 4 — LED3 |
| `LED_BLU` | U1 GPIO41 | Sheet 4 — LED4 |
| `BUZZER` | U1 GPIO42 | Sheet 4 — Q_BUZ base |

> **Note:** The I²C Bidirectional section (I2C_SDA / I2C_SCL) has been deleted. CN3704 has no I²C interface. GPIO8 and GPIO9 are no longer cross-sheet signals.

---

## KiCad 8 Notes

### Footprint Assignment Status
Passive footprints (all 0603 R and C) deferred to a back-annotation pass before Phase 5. Net and value data is complete. This has no impact on ERC.

### Recommended Footprints (For Back-Annotation Pass)

| Ref | KiCad Footprint |
|---|---|
| U1 | `RF_Module:ESP32-S3-WROOM-1` — use Espressif official KiCad library. Do not use generic castellated footprint; pad pitch is non-standard. |
| U6 | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` — verify land pattern against 74LVC2T45DC datasheet before layout. ⚠️ A10: BOM Line 6 currently lists SOT-363 (SC-70-6, 6-pin) — insufficient for 74LVC2T45 (8 nets). Update BOM to SOIC-8 at Phase 6. |
| J9 | Match to sourced LCSC part mechanical drawing at Phase 6. Use KiCad standard `Connector_USB:USB_C_Receptacle_XKB_U262-16XN-4BVC11` as starting point. |
| R (all 0603) | `Resistor_SMD:R_0603_1608Metric` |
| C (all 0603) | `Capacitor_SMD:C_0603_1608Metric` |

### ERC Behavior — Expected Hierarchical Warnings

KiCad 8 ERC will report unresolved hierarchical label pairs until Sheets 3 and 4 are drawn. This is expected and not an error in Sheet 2. Do **not** add local net labels to suppress these warnings — doing so will silently break cross-sheet connectivity.

Perform the full 4-sheet ERC pass only after Sheet 4 is confirmed clean in isolation.

### Schematic Text Annotations (On-Canvas)

```
[Near U6 DIR pin]
"DIR = GND (LOW) → B→A mode.
 5V Hall encoder (VCCB) → 3.3V ESP32 (VCCA).
 ⚠️ DO NOT change DIR to VCCA — inverts translation direction."

[Near J9 VBUS pins]
"VBUS intentionally NC — V1.
 Power board from J8 (24V barrel jack) during USB programming.
 5.1 kΩ CC pull-downs present — host will apply VBUS passively."

[Near R_BOOT / R_EN]
"No hardware BOOT button — V1.
 Flash procedure: pull GPIO0 LOW, toggle EN, release GPIO0."

[Near R_STRAP / R_ROM]
"GPIO45 → GND (R_STRAP 10k): locks VDD_SPI = 3.3V at reset.
 GPIO46 → GND (R_ROM 10k): disables ROM serial debug (V1 OK)."

[Near R_ADC_TOP / R_ADC_BOT]
"V_ADAPTER_SENSE divider: R1=100kΩ, R2=10kΩ
 V_ADC = 24V × (10k/110k) = 2.18V — adapter present
 V_ADC = 14.3V × (10k/110k) = 1.30V — battery-only (D_ORING active)
 Firmware threshold: < 1.636V (= 18V on rail) for >50 ms → initiate descent.
 ⚠️ GPIO8 = ADC1_CH7. Configure ADC_ATTEN_DB_11 in firmware — default covers only 0–0.8V."
```

---

## Open Actions Addressed This Session

| Action | Status | Notes |
|---|---|---|
| A3 — 74LVC2T45 DIR pins | ✅ Done | DIR = GND (LOW). Session Starter originally specified VCCA (wrong direction). Corrected. |
| A10 — ESP32 ADC adapter-loss monitor | ✅ Done | R_ADC_TOP (100 kΩ) and R_ADC_BOT (10 kΩ) placed on Sheet 2. GPIO8 = ADC1_CH7 = V_ADAPTER_SENSE. Divider verified: 2.18V at 24V in, 1.30V in battery-only mode, 1.636V threshold for 18V. Firmware attenuation note added to on-canvas annotation. |

---

## New Actions Logged This Session

| # | Action | Severity | Target |
|---|---|---|---|
| A11 | GPIO46 strapping pin — NC acceptable for V1 per Espressif Table 2. R_ROM added as explicit pull-down for production robustness. From existing 10 kΩ pool — no BOM delta. | LOW | ✅ Closed — R_ROM placed |
| A12 | GPIO45 VDD_SPI strap — floating causes undefined VDD_SPI rail, non-deterministic flash behavior on cold start. R_STRAP (10 kΩ to GND) added. From existing 10 kΩ pool — no BOM delta. | MEDIUM | ✅ Closed — R_STRAP placed |

> **A13 DELETED** — I²C pull-up timing constraint (t_r = 424 ns, 100 kHz standard mode limit). I²C bus removed with CN3704 swap. No I²C devices in design. Not applicable.

---

## Engineering Notes

**EN RC Network:** τ = R_EN × C_EN = 10 kΩ × 1 µF = 10 ms. The AMS1117 output (Sheet 1) has a typical turn-on ramp of ~2–5 ms from +5V ready. The 10 ms EN hold guarantees 3.3V ≥ VSUP(min) = 3.0V before EN asserts. Satisfies Espressif ESP32-S3 Hardware Design Guidelines §4.2.

**USB-C CC Resistor Physics:** The CC line is a resistor-divider between the host's pull-up (Rp) and the device's pull-down (Rd). Rd = 5.1 kΩ → host reads ~0.41V → Default USB power (UFP). Rd = 10 kΩ → Ra role → no VBUS, no flashing. The 5.1 kΩ value is non-negotiable.

**74LVC2T45 DIR = GND Confirmation:** At VCCA = 3.3V, DIR LOW selects B→A. Propagation delay t_pd ≈ 4.5 ns typical. JGY370 Hall encoder max frequency at 40 RPM: ~1.3 Hz. 4.5 ns propagation delay is entirely negligible at this signal frequency.

**V_ADAPTER_SENSE Divider (Sub-Circuit E):**
Governing equation: V_ADC = V_IN × R₂ / (R₁ + R₂)
- R₁ = 100 kΩ, R₂ = 10 kΩ
- V_ADC(24V) = 24 × 10/110 = **2.18V** — adapter present ✅
- V_ADC(14.3V) = 14.3 × 10/110 = **1.30V** — battery-only (D_ORING conducting)
- Firmware descent threshold: 18V → 18 × 10/110 = **1.636V** — clean midpoint between the two states
- Thevenin source Z = 100k ∥ 10k = 9.09 kΩ; settling time = 12τ ≈ 545 ns — negligible vs ADC sample period
- ADC1_CH7 loading error: 0.97% — negligible
- ⚠️ Must configure ADC_ATTEN_DB_11 in firmware. Default ADC_ATTEN_DB_0 saturates at 0.8V. Incorrect attenuation = firmware reads max value at all adapter-present states = descent never triggered correctly.

**PSRAM Pin Status:** ESP32-S3-WROOM-1 base variant (4 MB flash, no PSRAM suffix) does not use GPIO35/36/37 for PSRAM. Available as GPIO; NC in V1. If PSRAM variant substituted at sourcing, these pins become internally connected and must remain NC on PCB.

---

*Deliverable: WCR_Phase4_Sheet2_MCU_Core.md*
*Revision: 2026-05-20 — I²C bus removed, GPIO8 → V_ADAPTER_SENSE ADC, GPIO9 NC, A13 deleted*
*ERC Status: ⬜ Deferred — full 4-sheet ERC pass after Sheet 4 complete*
*In-sheet wiring: 0 known errors*
*Confirmed ready to proceed to Sheet 3 — Battery_Charger.kicad_sch*
