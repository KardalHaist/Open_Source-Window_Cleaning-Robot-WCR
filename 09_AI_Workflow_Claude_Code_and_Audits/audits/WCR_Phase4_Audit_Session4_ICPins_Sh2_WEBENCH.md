# WCR Phase 4 — Audit Session 4: IC Passive Cross-Reference, Sheet 2 (MCU_Peripherals)

**Tier:** 2D — WEBENCH / Datasheet Passive Cross-Reference
**Sheet:** 2 — `MCU_Peripherals.kicad_sch`
**Source of truth:** `WCR_V1_NETLIST.net` (Eeschema 9.0.6 export, 2026-05-26)
**ICs audited:** U1 (ESP32-S3-WROOM-1), U6 (74LVC2T45DC), J9 (USB_C_Receptacle_USB2.0_16P)
**Datasheets referenced:** ESP32-S3-WROOM-1 Datasheet v1.8 (Espressif); 74LVC2T45/74LVCH2T45 Rev 14 (Nexperia, 30 April 2024); USB Type-C Specification §4.5.1.3
**Audit date:** 2026-05-27

---

## Component Inventory — Sheet 2

Extracted from `MCU_Peripherals.kicad_sch` instance references:

| Ref | Value | Function |
|---|---|---|
| U1 | ESP32-S3-WROOM-1 | MCU + WiFi/BT module |
| U6 | 74LVC2T45DC | Bidirectional level translator (3.3V ↔ 5V) |
| J9 | USB_C_Receptacle_USB2.0_16P | USB-C connector (device/UFP) |
| R_EN1 | 10kΩ | EN pin RC delay resistor |
| C_EN1 | 1µF | EN pin RC delay capacitor |
| R_BOOT1 | 10kΩ | GPIO0 strapping pull-up |
| R_STRAP1 | 10kΩ | GPIO45 strapping pull-down |
| R_ROM1 | 10kΩ | GPIO46 strapping pull-down |
| R_ADC_TOP1 | 100kΩ | Battery ADC divider top |
| R_ADC_BOT1 | 10kΩ | Battery ADC divider bottom |
| C_74LVC_A1 | 100nF | VCCA (3.3V) bypass — U6 |
| C_74LVC_B1 | 100nF | VCCB (5V) bypass — U6 |
| R_CC1 | 5.1kΩ | USB-C CC1 Rd resistor |
| R_CC2 | 5.1kΩ | USB-C CC2 Rd resistor |

---

## 1. ESP32-S3-WROOM-1 — EN RC Circuit

**Datasheet reference:** Section 9, Figure 9-1 Peripheral Schematics; inline note.

> *"R = 10 kΩ and C = 1 µF. However, specific parameters should be adjusted based on the power-up timing of the module and the power-up and reset sequence timing of the chip."*

| Ref | Design Value | Datasheet Value | Match |
|---|---|---|---|
| R_EN1 | 10kΩ | 10kΩ | ✅ |
| C_EN1 | 1µF | 1µF | ✅ |

**Sanity check:**

```
τ = R × C = 10kΩ × 1µF = 10ms

3V3 rail settle time (TPS54331 soft-start + LDO response): ≈ 4ms
10ms hold > 4ms settle ✅

RC low-pass pole on EN:
  f_c = 1 / (2π × 10kΩ × 1µF) = 15.9 Hz
  → Filters supply-glitch noise from false EN release ✅
```

**Result: PASS**

---

## 2. ESP32-S3-WROOM-1 — Strapping Pins

**Datasheet reference:** Section 4, Table 4-1 (Default Configuration of Strapping Pins), Table 4-3 (Chip Boot Mode Control).

| Strapping Pin | Default | Required State | Design Ref | Design Value | Direction | Match |
|---|---|---|---|---|---|---|
| GPIO0 | Weak pull-up (1) | HIGH → SPI Flash Boot | R_BOOT1 | 10kΩ | Pull-up to 3.3V | ✅ |
| GPIO45 | Weak pull-down (0) | LOW → VDD_SPI = 3.3V | R_STRAP1 | 10kΩ | Pull-down to GND | ✅ |
| GPIO46 | Weak pull-down (0) | LOW → ROM print enabled | R_ROM1 | 10kΩ | Pull-down to GND | ✅ |

**Critical note on GPIO45:** If this pin floats HIGH at boot, VDD_SPI is forced to 1.8V. The on-board SPI flash is a 3.3V device — it will fail to initialize. R_STRAP1 prevents this. Do not remove.

**Result: PASS**

---

## 3. ESP32-S3-WROOM-1 — ADC Voltage Divider

**Datasheet reference:** No mandated value. Design choice. Verified against ADC input range (0–3.3V).

| Ref | Value | Function |
|---|---|---|
| R_ADC_TOP1 | 100kΩ | Divider top (BAT+ to ADC node) |
| R_ADC_BOT1 | 10kΩ | Divider bottom (ADC node to GND) |

**Sanity check:**

```
V_ADC = V_BAT × R_BOT / (R_TOP + R_BOT) = V_BAT × 10k / 110k = V_BAT × 0.09091

At V_BAT = 16.8V (full charge):     V_ADC = 1.527V ← within 0–3.3V range ✅
At V_BAT = 11.0V (trickle threshold): V_ADC = 1.000V ← readable ✅
At V_BAT = 17.6V (+5% overvoltage):  V_ADC = 1.600V ← well below 3.3V abs max ✅
```

**Firmware note:** ADC1_CH7 linearity degrades within 100mV of either rail edge (0–100mV, 3200–3300mV). Operating window of 1.0–1.6V is squarely in the linear region. No calibration offset needed for battery state-of-charge estimation.

**Result: PASS**

---

## 4. 74LVC2T45DC — Decoupling

**Datasheet reference:** Nexperia Rev 14, Section 13.1, Figure 12 (Unidirectional logic level-shifting application). No explicit capacitor value mandated. Bypass caps shown on both VCC(A) and VCC(B) in reference circuit.

| Ref | Value | Rail | Match |
|---|---|---|---|
| C_74LVC_A1 | 100nF | VCCA = +3.3V | ✅ |
| C_74LVC_B1 | 100nF | VCCB = +5V | ✅ |

Both supply rails bypassed with 100nF 0402 X7R per standard practice. No deviation from reference circuit.

**DIR pin note (from schematic text annotation):** DIR = GND (LOW) → B→A translation mode. VCCB (5V) encoder signals → VCCA (3.3V) ESP32 GPIOs. Correct for this application. DIR must NOT be tied to VCCA — confirmed correct.

**Result: PASS**

---

## 5. USB-C J9 — CC Resistors

**Reference:** USB Type-C Specification §4.5.1.3 — UFP (Upstream Facing Port / Device / Sink).

| Ref | Value | Spec | Match |
|---|---|---|---|
| R_CC1 | 5.1kΩ | Rd = 5.1kΩ ± 20% | ✅ |
| R_CC2 | 5.1kΩ | Rd = 5.1kΩ ± 20% | ✅ |

**Sanity check:**

```
Rd tolerance window: 5.1kΩ ± 20% = 4.08kΩ to 6.12kΩ
Design value: 5.1kΩ → dead center of window ✅
```

Both CC1 and CC2 must be populated for correct cable orientation-independent detection. Both present. Signals to host: device requesting 5V/0.9A standard power profile.

**VBUS note:** VBUS pin on J9 is NC (not connected). The USB-C port is used for firmware download/debug only via the ESP32-S3 native USB peripheral — not as a power input. This is correct.

**Result: PASS**

---

## 6. ⚠️ FINDING — HIGH — ESP32 VDD33 Local Decoupling Missing

**Datasheet reference:** ESP32-S3-WROOM-1 Datasheet v1.8, Section 9, Figure 9-1 Peripheral Schematics.

Espressif places **C1 = 22µF** and **C3 = 100nF** directly on the VDD33 net local to the module in their reference design. Sheet 2 has **zero capacitors on the +3.3V net** at U1.

The only +3.3V bulk capacitance currently in the design is C_OUT_LDO on Sheet 1 (AMS1117 output). That capacitor is at the LDO output — potentially centimeters away from U1 pad 2 (3V3) on the final PCB.

**Failure mechanism:**

```
Parasitic trace inductance: ≈ 1nH/mm
Assumed LDO-to-ESP32 trace distance: 30mm → L_trace ≈ 30nH

ESP32-S3 WiFi TX current burst: ΔI = 500mA, rise time ≈ 100ns

Voltage sag = L × dI/dt = 30nH × (0.5A / 100ns) = 150mV

3.3V - 150mV = 3.15V

ESP32-S3 brownout detector default threshold: 2.94V
Margin from sag to brownout: 3.15V - 2.94V = 210mV — marginal.
Any additional trace inductance (connector, via, longer routing) closes this margin.
```

The C_OUT_LDO reservoir cannot source charge through 30nH of trace inductance fast enough to respond to a 100ns current transient. Local decoupling at U1 is the only effective mitigation.

**Fix:**

Add the following two components to the MCU_Peripherals sheet on the +3.3V net:

| New Ref | Value | Package | Placement |
|---|---|---|---|
| C_ESP_BULK | 10µF / 10V / X5R | 0805 | Adjacent to U1 pad 2 (3V3) |
| C_ESP_BYPS | 100nF / 10V / X7R | 0402 | Adjacent to U1 pad 2 (3V3) |

**DC bias derating warning:** Do NOT use 6.3V-rated ceramics on the 3.3V rail.

```
10µF X5R 0805, 6.3V rated, at 3.3V bias: retains ≈ 20–40% → effective ~2–4µF
10µF X5R 0805, 10V rated,  at 3.3V bias: retains ≈ 70%     → effective ~7µF

Always use 2× voltage-rated parts for ceramics on any rail.
```

**BOM impact:** 10µF 0805 10V X5R is the same family as C_IN_CHG1 and C_OUT_CHG1 (Sheet 3) — likely already in pool. 100nF 0402 X7R is already in pool (used throughout design). Net unique value impact: +0 if 10µF 10V already present, +1 if not.

---

## Findings Table

| Tier | Sheet | Ref | Issue | Severity | Fix |
|---|---|---|---|---|---|
| 2D | 2 | U1 | No local decoupling on VDD33 (+3.3V). WiFi TX transient sag 150mV, 210mV margin above brownout. | **HIGH** | Add C_ESP_BULK (10µF 0805 10V X5R) + C_ESP_BYPS (100nF 0402 X7R) on +3.3V at U1 |

**Zero CRITICAL findings. One HIGH finding.**

---

## Per-IC Verdict

| IC / Device | Verdict | Notes |
|---|---|---|
| U1 — ESP32-S3-WROOM-1 | **PASS with action** | EN RC ✅, Strapping ✅, ADC ✅. Add local VDD33 decoupling before layout. |
| U6 — 74LVC2T45DC | **PASS** | Both VCC rails bypassed, DIR correct |
| J9 — USB-C | **PASS** | Both Rd resistors present, VBUS NC correct |

## Session Verdict

**TIER 2D — Sheet 2 Passive Cross-Reference: PASS with one HIGH finding.**

One action item before Phase 5 layout: add C_ESP_BULK + C_ESP_BYPS to MCU_Peripherals sheet on +3.3V net adjacent to U1.

---

## Open Actions

| # | Item | Status | Owner |
|---|---|---|---|
| A17 | Add C_ESP_BULK (10µF 0805 10V X5R) to MCU_Peripherals +3.3V net | 🔴 OPEN | Schematic |
| A18 | Add C_ESP_BYPS (100nF 0402 X7R) to MCU_Peripherals +3.3V net | 🔴 OPEN | Schematic |
| A19 | Verify 10µF 10V X5R is in BOM pool — if not, add as new unique value | 🔴 OPEN | BOM |

---

## Cross-Reference Audit Status — All Sheets

| Sheet | Session | ICs Audited | Status |
|---|---|---|---|
| 1 — PWR_Rails | Session 2 + WEBENCH | TPS54331, AMS1117, AO4407A | ✅ COMPLETE — C_COMP2 (10pF) added, AMS1117 C_OUT upgraded to 22µF tantalum |
| 2 — MCU_Peripherals | **Session 4 (this doc)** | ESP32-S3, 74LVC2T45, USB-C | ✅ COMPLETE — A17/A18/A19 open |
| 3 — Battery_Charger | Session 3 | CN3704, AO3407A, SS54 | ✅ COMPLETE — all values confirmed |
| 4 — Motor_Sensing | Session 5 (next) | DRV8874×2 | 🔴 PENDING |

---

*Deliverable: WCR_Phase4_Audit_Session4_ICPins_Sh2_WEBENCH.md*
*Tier 2D — per WCR_Phase4_PrePCB_Audit_Plan.md*
*Audit date: 2026-05-27*
*Netlist: WCR_V1_NETLIST.net — Eeschema 9.0.6 export 2026-05-26*
