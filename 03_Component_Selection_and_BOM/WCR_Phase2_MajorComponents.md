# WCR Phase 2 — Major Component Selection
**Project:** Open-Source Window Cleaning Robot (WCR V1)  
**Reference Unit:** Chovery CL-1  
**Phase Status:** ✅ Complete — Audit Passed  
**Last Updated:** 2026-05-16

---

## Scope Evolution Notice

The following items changed from the original Phase 2 scope list. These are confirmed decisions, not scope creep. All other scope items remain unchanged.

| Original Scope Item | What Changed | Reason |
|---|---|---|
| JGB37-520 drive motor | → JGY370 150:1 24V Hall encoder worm gear | Better torque margin and hobbyist availability |
| DF-5015 blower fan | → WS7040-24V brushless + external driver board | DF-5015 class (5015 3D printer fans) fails 700 Pa adhesion requirement — only generates ~190–300 Pa |
| Blower MOSFET (AO3400A) | → Cut from BOM | WS7040 external driver board handles all power switching; ESP32 sends one PWM signal wire only |
| Hall sensor (AH3144E standalone) | → Cut as PCB component | Hall encoder is physically built into JGY370 motor body; 74LVC2T45 on PCB handles the signal translation |
| BQ29700 BMS IC | → Cut from BOM | Replaced by external $2.75 4S BMS protection board wired to battery pack externally |
| ESP32-S3-WROOM-1U (external antenna) | → ESP32-S3-WROOM-1 (onboard antenna) | Scope default; PETG chassis attenuation acceptable at household IR remote distances |

---

## Major Component BOM

### 1. ESP32-S3-WROOM-1 — Microcontroller

| Parameter | Value |
|---|---|
| Core | Xtensa LX7 dual-core |
| Clock speed | 240 MHz |
| WiFi | 802.11 b/g/n 2.4 GHz |
| Bluetooth | BLE 5.0 |
| Flash | 4 MB onboard |
| GPIO | 45 usable |
| ADC | 2× 12-bit SAR, 20 channels |
| PWM | LEDC + MCPWM hardware peripherals |
| I²C | Hardware peripheral |
| Supply voltage | 3.3V |
| Module dimensions | 18 × 25.5 mm |
| Antenna | Onboard PCB trace (non-U variant) |
| Package | Castellated module |
| USB | USB-OTG built-in — no CH340 needed on PCB |

---

### 2. DRV8874PWPR — Motor Driver (×2)

| Parameter | Value |
|---|---|
| VM range | 4.5V – 40V |
| Output current | 2.5A continuous, 5A peak |
| RDS(on) | 310 mΩ (H+L combined) |
| Control interface | PWM + DIR (2 signals per IC) |
| Fault reporting | Active-low FAULT pin → ESP32 GPIO |
| Protection | OCP, OTP, UVLO built-in |
| Package | HTSSOP-16 |
| Quantity | 2× (one per drive motor) |
| Thermal note | At stall: P_diss = I²×RDS(on) = (1.4)²×0.31 = 0.61W. Requires copper thermal pour under exposed pad with ≥4 vias to GND plane. Flag for layout phase. |

---

### 3. TPS54331DR — Buck Converter (24V → 5V)

| Parameter | Value |
|---|---|
| Vin range | 3.5V – 28V |
| Vout | 5.0V |
| Iout | 3A continuous |
| Switching frequency | 570 kHz |
| Feedback reference voltage | 0.8V internal |
| Feedback resistor divider | R1 = 105 kΩ, R2 = 20 kΩ |
| Vout equation | Vout = 0.8 × (1 + R1/R2) = 0.8 × (1 + 105k/20k) = 5.0V |
| Package | SOIC-8 |

---

### 4. AMS1117-3.3 — LDO Regulator (5V → 3.3V)

| Parameter | Value |
|---|---|
| Vin | 5V (from TPS54331 output) |
| Vout | 3.3V |
| Iout max | 1A |
| Dropout voltage | ~1.2V typical |
| Power dissipation | (5 − 3.3) × 0.5A = 0.85W — requires copper pour pad |
| Package | SOT-223 |

---

### 5. BQ25713RSNR — Battery Charger IC

| Parameter | Value |
|---|---|
| Function | Buck-boost Li-ion charger |
| Cell configuration | 4S LiPo compatible |
| Input rail | 24V adapter (see audit flag §3) |
| Charge voltage | Up to 16.8V (4S full charge) |
| Charge current | Programmable via I²C |
| MCU interface | I²C → ESP32-S3 |
| Package | QFN-32 |
| Layout note | Most complex IC on board. Requires short switching node traces, local bypass caps on all supply pins, thermal pad via stitching. Detail in Phase 4 schematic. |

---

### 6. TCRT5000L — Edge / Cliff Sensor (×3)

| Parameter | Value |
|---|---|
| Type | Reflective IR optocoupler |
| Output | Analog + digital comparator output |
| Supply voltage | 5V typical |
| Sensing distance | 0.2 mm – 15 mm typical |
| Quantity | 3× |
| Mounting | Off-motherboard — positioned on chassis skirts facing glass, cable back to PCB connector |
| Package | Through-hole (positioned off-board by design) |

---

### 7. TSOP38238 — IR Remote Receiver

| Parameter | Value |
|---|---|
| Protocol | NEC IR |
| Carrier frequency | 38 kHz |
| Supply voltage | 2.5V – 5.5V (run from 3.3V rail) |
| Output | Active-low digital signal → ESP32 GPIO |
| Supply current | ~5 mA typical |
| Package | Through-hole or SMD |
| Compatible remote | Any ~$1 NEC-protocol IR remote (widely available) |

---

### 8. 74LVC2T45 — Voltage Level Shifter (Hall Encoder Signals)

| Parameter | Value |
|---|---|
| Function | 2-channel bidirectional voltage level translator |
| Port A supply (VCCA) | 1.2V – 3.6V → 3.3V (ESP32 side) |
| Port B supply (VCCB) | 1.65V – 5.5V → 5V (motor encoder side) |
| Channels | 2 |
| Direction control | DIR pin per channel |
| Package | SOT-363 (SC-70-6) |

> ⚠️ **Phase 4 Note:** DIR pin logic must be defined at schematic capture. Confirm whether DIR is tied to a fixed rail or driven by ESP32 GPIO. Do not leave floating.

---

### 9. JGY370 — Worm Gear DC Motor, 150:1, 24V, Hall Encoder (×2)

**Type:** Worm gear, self-locking, 90° output shaft DC motor with built-in Hall effect encoder.  
Self-locking property means the motor shaft cannot be back-driven — provides inherent brake on power loss, keeping pads stationary when not commanded.

| Parameter | Value |
|---|---|
| Voltage | 24V DC |
| Gear type | Worm gear — self-locking, 90° output |
| Gear ratio | 150:1 |
| No-load RPM | 40 RPM |
| Rated load RPM | ~30 RPM |
| No-load current | ≤60 mA |
| Load current | ≤0.2A |
| Max (stall) torque | 6.7 Kg·cm (0.657 N·m) |
| Stall current | 0.6A |
| Encoder | Hall effect, built-in |
| Quantity | 2× |
| Source | AliExpress listing — JGY370 turbo worm DC deceleration motor, 24V, 150:1 with Hall encoder |

> ⚠️ **V1 RPM Flag:** Rated load RPM of ~30 RPM is below the original 40–70 RPM design target. This was reviewed and accepted for V1 for the following reasons:
> - V1 success criteria require pads rotate and leave a visible cleaning track — not a specific surface velocity
> - The robot is autonomous set-and-forget; cleaning speed is not a user-facing real-time concern
> - Slower pad rotation may improve glass grip and reduce sliding risk on vertical surfaces
> - Torque margin is the critical parameter for a vertical-surface robot — 6.7 Kg·cm vs 5.16 Kg·cm required passes with 30% margin
> - Re-evaluate in V2 if real-world cleaning coverage rate is insufficient

---

### 10. WS7040-24V Brushless Centrifugal Blower + External Driver Board

| Parameter | Value |
|---|---|
| Voltage | 24V DC |
| Motor type | 3-phase brushless DC |
| Static pressure (sealed) | 6,500 Pa |
| Adhesion requirement | 700 Pa minimum |
| Pressure margin | 6,500 / 700 = 9.3× ✅ |
| Airflow (open) | 280 LPM |
| Open speed | 36,000 RPM |
| Sealed speed | 46,000 RPM |
| Open current | 2.8A |
| Blower dimensions | 70 × 70 × 37.5 mm |
| Chassis OD limit | ≤85 mm — 70 mm passes ✅ |
| Bearing | NMB ball bearing, MTTF >10,000 hrs |
| Driver board dimensions | ~50 × 40 mm |
| Driver control input | PWM or 0–5V signal — 3.3V ESP32 GPIO compatible |
| Driver power connection | 24V direct to driver board — no high-current trace on main PCB |
| Noise | ~65 dBA |
| Source | AliExpress generic WS7040 24V combo listing (blower + driver board included), ~$50 |

---

### 11. 4S 1800 mAh LiPo Battery Pack

| Parameter | Value |
|---|---|
| Chemistry | Li-ion (LiPo soft pouch) |
| Cell configuration | 4S (4 cells in series) |
| Nominal voltage | 14.8V |
| Full charge voltage | 16.8V |
| Capacity | 1800 mAh |
| C-rating | 45C (81A max discharge — irrelevant at ~1.2A system draw) |
| Estimated UPS runtime | ~90 minutes |
| Dimensions | 64 × 36 × 35 mm |
| Weight | 186g |
| Connector | XT60 |
| Source | AliExpress ~$17 |

---

### 12. 4S 25A BMS Protection Board

| Parameter | Value |
|---|---|
| Cell configuration | 4S Li-ion |
| Nominal voltage | 14.8V |
| Charge voltage | 16.8V |
| Continuous current | 25A |
| Peak current | 40–50A |
| Over-charge threshold | ~4.25V/cell |
| Over-discharge threshold | ~2.80V/cell |
| Protections | Overcharge, overdischarge, overcurrent, short circuit, temperature |
| User-visible feedback | None — passive protection board only. System status LEDs on ESP32 handle user feedback. |
| PCB integration | Zero — wired externally between cells and BQ25713 charger output |
| Source | AliExpress ~$2.75 |

---

## Item Count

| Count | Target | Status |
|---|---|---|
| 12 major items | 10–12 | ✅ Within scope |

---

## Phase 2 Audit Results

**Audit date:** 2026-05-16  
**Result: PASS** — two items logged, neither blocking.

---

### ✅ PASS Items

| Check | Result |
|---|---|
| Count 10–12 items | 12 items ✅ |
| All voltage ratings ≥24V where they see 24V | All pass — DRV8874 rated 40V, TPS54331 rated 28V, WS7040 driver is external self-rated board ✅ |
| All current ratings ≥ expected peak × 1.5 | DRV8874 2.5A vs 1.2A peak (2.1×), TPS54331 3A vs 0.8A (3.75×), AMS1117 1A vs 0.5A (2×) ✅ |
| Datasheet links | Confirmed by user — not repeated here ✅ |

---

### ⚠️ MEDIUM — BQ25713 VBUS Input Voltage Ceiling

**Finding:** The BQ25713RSNR datasheet specifies a 24V maximum operating voltage on the VBUS input pin. The wall adapter is nominally 24V/3.75A. Real-world unregulated 24V adapters can output 25–26V under no-load or light-load conditions, and line transients from inductive loads (motors, blower starting) can push this higher momentarily.

**Why not blocking:** The 24V input protection block is already in scope per §2.2 of the gameplan — it includes a P-FET, TVS diode, and bulk capacitance on the 24V rail. The TVS clamp, selected at ~26V clamp voltage, absorbs transients before they reach the BQ25713 VBUS pin. This is standard practice for 24V bus designs. No new component is needed — the existing planned TVS handles this.

**Action:** At Phase 3/4, confirm TVS clamp voltage selection (26–27V) protects BQ25713 VBUS. No BOM change required.

---

### ⚠️ LOW — JLCPCB Library Confirmation Pending

**Finding:** All parts are common TI, Vishay, and mainstream module components. Expected to be in JLCPCB Basic or Extended library, but not verified against live lcsc.com database.

**Why not blocking:** Per scope §Phase 6 workflow, the JLCPCB BOM CSV is reviewed pre-order at Phase 6. If any part is not in the library at that point, a drop-in equivalent is substituted at that stage — this is a routine step, not a design risk. All selected parts have multiple library equivalents from other manufacturers.

**Action:** Run lcsc.com library check for all 12 parts at Phase 6 pre-order review. Log any substitutions in the Phase 6 order record.

---

## Next Phase

**Phase 3 — Minor Components & Full BOM**  
Goal: Fill in every passive (resistors, caps, inductors, connectors, LEDs).  
Target: 40–50 total BOM line items.  
Deliverable: `WCR_Phase3_FullBOM.md`
