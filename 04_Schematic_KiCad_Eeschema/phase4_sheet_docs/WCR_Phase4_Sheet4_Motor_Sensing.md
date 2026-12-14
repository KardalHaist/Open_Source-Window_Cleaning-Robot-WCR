# WCR Phase 4 — Sheet 4 Deliverable
## Motor_Sensing.kicad_sch

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Sheet:** 4 of 4 — Motor_Sensing.kicad_sch
**KiCad Version:** 8
**Revision:** Rev F — 2026-05-26 — **CRITICAL correction:** U7/U8 VREF strapping reverted GND → +3.3V. Audit Session 4 confirmed VREF=GND forces current-regulation trip I_TRIP=0A (DRV8874 §7.3.3.2), preventing both motors from driving. Rev D introduced this fault by misreading the datasheet; Rev F reverts it. IMODE rationale also corrected (fixed-off-time chopping, not "voltage PWM"). +0 unique values, +0 components — net reassignment only. Part count 49 (unchanged).
**Status:** ✅ VREF corrected on U7/U8 in schematic. Re-run ERC to confirm 0/0 before Phase 5 layout.

---

## SECTION 8 RESOLUTION SUMMARY (Rev B → Rev C)

Two components were flagged in Rev B Section 8 as unverified. Both datasheets have now been read.
Results below. Every flagged item is either ✅ CONFIRMED AS-IS or ❌ CORRECTION REQUIRED WITH FIX.

---

### Component 1: AO3400A (Q2 — Buzzer Low-Side Switch)

**Datasheet:** Alpha & Omega Semiconductor AO3400A, Rev 3, Dec 2011.

---

#### Item A: SOT-23 Pin Assignment (Gate / Source / Drain)

**Flag from Rev B:** "Incorrect pin wiring means Q2 either never switches or has gate shorted to drain. Must be verified pin-for-pin before KiCad entry."

**Datasheet finding:** SOT-23 top-view diagram, page 1:
- Pin 1 = **Gate (G)** — bottom-left in top-view
- Pin 2 = **Source (S)** — bottom-right in top-view
- Pin 3 = **Drain (D)** — top in top-view

**Cross-reference to Rev B netlist (Sub-circuit 9):**

| Netlist connection | Required | Correct? |
|---|---|---|
| Q2.G → R36.Pin2 → GPIO42 | Gate to drive signal | ✅ |
| Q2.S → GND | Source to GND (N-ch low-side) | ✅ |
| Q2.D → BUZ_NEG_NODE → BZ1.Pin2 | Drain to load | ✅ |

**Verdict: ✅ CONFIRMED AS-IS.** Pin assignment in netlist is correct for low-side N-channel switch topology. No KiCad entry change required.

**KiCad entry note:** Use `Transistor_FET:AO3400A` from the KiCad library. The symbol uses functional labels G/S/D which map to the correct physical SOT-23 pins automatically via the footprint. Do not use a generic `NMOS_GSD` symbol as it may have different pin-number-to-function mapping.

---

#### Item B: V_GS(th) Maximum Threshold

**Flag from Rev B:** "V_GS(th) max assumed 2.5V from memory. If actual max ≥ 3.3V, GPIO42 cannot fully enhance device — buzzer will not switch cleanly."

**Datasheet finding:** Electrical Characteristics table, page 2, Static Parameters:

| Symbol | Min | Typ | Max | Unit |
|---|---|---|---|---|
| V_GS(th) | 0.65 | 1.05 | **1.45** | V |

**❌ CORRECTION REQUIRED — V_GS(th) max is 1.45V, not 2.5V as stated in Rev B A14.**

The direction of the error is favorable: the actual threshold is *lower* than assumed, not higher. This makes the design more robust, not less. The circuit logic in A14 is still valid; only the stated number is wrong.

**Corrected margin calculation:**

```
V_GS_drive   = 3.3V  (GPIO42 HIGH)
V_GS(th) max = 1.45V (datasheet Table, page 2)
Gate overdrive margin = 3.3V − 1.45V = 1.85V
```

Rev B stated a margin of 0.8V (3.3 − 2.5). Actual margin is 1.85V — 2.3× better than assumed. Full enhancement confirmed with greater confidence.

**R_DS(on) at V_GS = 3.3V:**
Datasheet specifies R_DS(on) < 48mΩ at V_GS = 2.5V (worst case, page 2). At V_GS = 3.3V, Figure 5 (R_DS(on) vs V_GS) shows the curve is falling steeply between 2.5V and 4.5V. Interpolating linearly (conservative): R_DS(on) at 3.3V ≈ 38mΩ.

**Thermal check at Q2:**

Active piezo buzzer typical current = 30–40mA. Use 40mA worst case:
```
P_Q2 = I² × R_DS(on) = (40 × 10⁻³)² × 38 × 10⁻³ = 60.8 µW
```
60.8 µW << 900mW P_D(max) at 70°C. Thermal concern: zero. ✅

**Corrected A14 text (replaces Rev B wording):**

> **A14 — Q_BUZ Decision ✅ CLOSED (Rev C corrected)**
> AO3400A RETAINED for Q_BUZ.
> V_GS(th) max = **1.45V** (datasheet confirmed, Rev 3 Dec 2011, Table page 2).
> GPIO42 = 3.3V → V_GS overdrive margin = 3.3 − 1.45 = **1.85V** → full enhancement confirmed.
> R_DS(on) at V_GS = 3.3V ≈ 38mΩ (interpolated from Fig 5). P_Q2 ≈ 61µW at 40mA load. Thermal: negligible.
> BOM unique count: **46** (unchanged). AO3400A already in pool.
> Designator on Sheet 4: Q2 (Q1 = AO3407A on Sheet 3).

**This correction propagates to one netlist comment in Section 2.9.** See corrected comment below.

---

### Component 2: TCRT5000L (OPT1/OPT2/OPT3 — IR Edge Sensors)

**Datasheet:** Vishay TCRT5000 / TCRT5000L, Document 83760, Rev 1.7, 17-Aug-09.

---

#### Item C: Pin Assignments — Duplicate "C" Label Hazard

**Flag from Rev B:** "KiCad symbol shows Pin 1 = C (collector), Pin 2 = E (emitter), Pin 3 = A (LED anode), Pin 4 = C (LED cathode). Duplicate `C` label on Pin 1 and Pin 4 is a known hazard. Wiring must be verified by pin number, not label name."

**Datasheet finding:** Top-view package diagram (Figure 19156_1, page 1) shows the 4-lead leaded package with the following physical arrangement when viewed from the top:

```
Upper-left:  C  (phototransistor Collector)
Upper-right: A  (IR LED Anode)
Lower-left:  E  (phototransistor Emitter)
Lower-right: C  (IR LED Cathode — same letter, different device)
```

The package physically separates the two sub-devices: the phototransistor leads (C, E) are on the left column; the IR LED leads (A, cathode) are on the right column.

**Cross-reference to Rev B netlist (Sub-circuit 4):**

| Netlist connection | Function | Correct? |
|---|---|---|
| OPT1.A → R24.Pin2 → +5V via 1kΩ | LED anode — upper-right pin | ✅ |
| OPT1.K → GND | LED cathode — lower-right pin | ✅ |
| OPT1.C → R27.Pin2 (pull-up to +3.3V) | Collector — upper-left pin | ✅ |
| OPT1.E → GND | Emitter — lower-left pin | ✅ |

The functional connections in the netlist are correct. The LED cathode is correctly tied to GND (lower-right); the phototransistor collector is correctly tied to the pull-up (upper-left). The two "C" labels refer to physically distinct pins on opposite sides of the package.

**Verdict: ✅ CONFIRMED AS-IS.** Netlist wiring is correct.

**Revised KiCad entry procedure for TCRT5000L (replaces Rev B Section 4.6):**

When placing OPT1/OPT2/OPT3, use `Sensor_Optical:TCRT5000L` from the KiCad library. Before drawing any wires, verify pin positions by hovering each pin in the symbol and reading the function label in the status bar:
- The pin connecting to `+5V → 1kΩ → IR_LED_NODE` must show function **A** (anode)
- The pin connecting to GND on the LED side must show function **K** or **C** — confirm it is the *lower-right* physical pin (cathode), NOT the upper-left (collector)
- The pin connecting to the `+3.3V` pull-up (IR_OUT_NODE) must show function **C** — confirm it is the *upper-left* physical pin (collector)
- The pin connecting to GND on the transistor side must show function **E** (emitter)

If the KiCad library symbol uses "C" for both collector and cathode with no disambiguating subscript, add a small text note on the schematic near OPT1/2/3: "C(collector) = pull-up side; C(cathode) = LED GND side." This is a schematic documentation aid, not a wiring change.

---

#### Item D: LED Forward Current — R24/R25/R26 = 1kΩ Validity

**Flag from Rev B:** "Need datasheet to confirm IF = 3.8mA is within recommended operating range for reliable IR detection distance on glass."

**Datasheet findings:**

Absolute Maximum Ratings (page 1):
- I_F max = **60mA**
- I_F(surge) = 3A for t ≤ 10µs

Basic Characteristics (page 2):
- V_F at I_F = 60mA: Typ = 1.25V, Max = 1.50V
- At I_F = 3.8mA, extrapolating from Figure 4 (Forward Current vs Forward Voltage): V_F ≈ **1.0V**

**Corrected I_LED calculation:**

Rev B used V_F = 1.2V (conservative). Datasheet Figure 4 gives V_F ≈ 1.0V at 3.8mA.

```
I_LED = (V_supply − V_F) / R = (5.0 − 1.0) / 1000 = 4.0mA
```

Difference from Rev B estimate (3.8mA): +0.2mA. Not material. R24/R25/R26 = 1kΩ confirmed.

**Safety margin vs. absolute maximum:**
```
I_LED = 4.0mA << I_F_max = 60mA    →   6.7% of maximum. Safe. ✅
```

**Functional adequacy check — will the output register as logic LOW on ESP32?**

ESP32-S3 V_IL threshold = 0.25 × V_DD = 0.25 × 3.3V = **0.825V**

The phototransistor output circuit: +3.3V → R_pullup (10kΩ) → V_out node → collector → emitter → GND.

For V_out < 0.825V, the required collector current is:
```
I_C(min) = (V_pullup − V_IL) / R_pullup = (3.3 − 0.825) / 10,000 = 247µA
```

From Figure 8 (CTR vs I_F) at I_F = 4.0mA:
The CTR curve at V_CE = 5V shows approximately **10–15%** at I_F = 4mA (curve is declining from ~30–50% at I_F = 20mA). Using CTR_min = 10%:

```
I_C = CTR × I_F = 0.10 × 4.0mA = 400µA
```

Required: 247µA. Available: 400µA. **Margin: (400 − 247) / 247 = +62%.**

V_out when transistor on (saturated):
```
V_out = V_CEsat + (I_C × R_pullup ... )
```
More precisely: the transistor clamps V_out to approximately V_CE(sat). From Basic Characteristics table: V_CE(sat) = 0.4V (at I_F = 10mA, I_C = 0.1mA). At I_F = 4mA with CTR = 10%, I_C = 400µA.

```
V_out_low = 3.3V − (400µA × 10kΩ) = 3.3V − 4.0V
```
This would go negative, which means the transistor is saturated and V_out is clamped to V_CE(sat) ≈ 0.2–0.4V — well below V_IL of 0.825V. ✅

**Verdict: ✅ CONFIRMED AS-IS.** R24/R25/R26 = 1kΩ from +5V gives I_LED ≈ 4.0mA. Output transistor sinks sufficient current to pull V_out below ESP32 V_IL with 62% margin at worst-case CTR. No resistor change required.

**Bench verification flag (non-blocking):** The CTR at I_F = 4mA is on the lower portion of the curve. The datasheet test conditions use a mirror reflector at D = 12mm. Glass surface reflectivity is lower than a mirror. Bench-verify edge detection threshold at Phase 8 by sweeping sensor distance over glass and frame material. If logic LOW threshold is marginal on actual glass, reduce R24/R25/R26 from 1kΩ to **680Ω** (existing E12 value — **check if 680Ω is already in BOM pool before assuming +1 unique value**). At 680Ω: I_LED = (5 − 1.0) / 680 = 5.9mA, improving CTR by ~30–40%.

---

#### Item E: Phototransistor V_CEO Rating

**Flag from Rev B:** "Need to confirm collector-emitter breakdown voltage is safely above +3.3V pull-up rail."

**Datasheet finding:** Absolute Maximum Ratings and Basic Characteristics (page 2):

| Parameter | Symbol | Value | Unit |
|---|---|---|---|
| Collector-emitter voltage (output) | V_CEO | **70** | V |
| Emitter-collector voltage | V_ECO | 5 | V |

**Margin check:**
```
V_CEO = 70V
V_pullup = 3.3V
Derating factor = 70 / 3.3 = 21.2×
```

**Verdict: ✅ CONFIRMED AS-IS.** 21× margin. No concern.

---

## UPDATED PRE-WORK DECLARATIONS

### A14 — Q_BUZ Decision ✅ CLOSED (Rev C — threshold corrected)
**AO3400A RETAINED for Q_BUZ.**
- V_GS(th) max = **1.45V** (AO3400A datasheet, Static Parameters table, page 2 — Rev B value of 2.5V was incorrect).
- GPIO42 = 3.3V → overdrive margin = 3.3 − 1.45 = **1.85V** → full enhancement confirmed.
- R_DS(on) at V_GS = 3.3V ≈ 38mΩ (Fig 5 interpolation). P_Q2 ≈ 61µW at 40mA buzzer load.
- BOM unique count: **46** (unchanged). AO3400A already in pool.
- Designator on Sheet 4: Q2 (Q1 = AO3407A on Sheet 3).

### A2 — C_VCP Wiring ✅ CONFIRMED CRITICAL (unchanged from Rev B)
**C_VCP_A: VCP pin → C_VCP_A Pin1; C_VCP_A Pin2 → VM_A_NODE (+24V net)**
**C_VCP_B: VCP pin → C_VCP_B Pin1; C_VCP_B Pin2 → VM_B_NODE (+24V net)**
- Value: 100nF / 50V / X7R / 0603. +0 unique values.
- **C_VCP Pin 2 must NOT connect to GND.**

### A17 — CHG_STATUS / DONE_STATUS ✅ ADDRESSED (unchanged from Rev B)
- I_LED = (3.3V − 2.0V) / 180Ω = 7.2mA (red). Within CN3704 sink spec.
- All components from existing pools. +0 unique values.

---

## BOM STATE — ENTERING SHEET 4

| Metric | Value |
|---|---|
| Unique component values entering Sheet 4 | 45 |
| Guardrail | 32–48 |
| Headroom remaining | 3 |
| New unique values added on Sheet 4 | **1** (22nF — C_CP charge pump flying cap) |
| Unique component values exiting Sheet 4 | **46** ✅ |

> ⚠️ **FLAG (unchanged from Rev B):** Verify 180Ω resistor value appears in WCR_Phase3_FullBOM.md before KiCad entry. If absent, +1 unique value → count = 47. Still within guardrail but must be logged.

---

## SECTION 1 — COMPONENT PLACEMENT LIST

**Total Sheet 4 components: 49** (C22 and C26 removed Rev D; C28B added Rev E)

### Sub-circuit 1: DRV8874_A — Motor A Driver (7 parts)

> ⚠️ **Rev D/F:** DRV8874PWPR has **no external VCC pin**. Logic supply is derived internally from VM. C22 removed. **VREF → +3.3V** (Rev F correction — disables current regulation per §7.3.3.2: requires IPROPI→GND *and* VREF>GND. VREF→GND, as Rev D wrongly specified, sets I_TRIP=0 and the motor never drives). IMODE → GND added (was missing from all prior revisions — floating IMODE = ERC error; GND selects fixed-off-time chopping, Quad-Level 1).

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| U7 | Motor driver IC — Motor A | DRV8874PWPR | HTSSOP-16 (PWP) | Phase 2 BOM major IC |
| C20 | VM decoupling — HF bypass | 100nF / 50V / X7R | 0603 | 100nF pool — place ≤1mm from VM pins |
| C21 | VM decoupling — bulk | 10µF / 50V / X5R | 0805 | 10µF pool |
| ~~C22~~ | ~~VCC bypass~~ | **REMOVED** | — | **Rev D: No external VCC pin on DRV8874. C22 deleted.** |
| C23 | VCP bootstrap cap | 100nF / 50V / X7R | 0603 | 100nF pool — A2: VCP→VM, NOT GND |
| C_CP_A | Charge pump flying cap | 22nF / 50V / X7R | 0603 | New unique value — CPH↔CPL |
| R20 | nFAULT pull-up | 10kΩ / 1% | 0603 | 10kΩ pool — to +3.3V |
| J10 | Motor A output connector | 2-pin JST-XH | Through-hole | 2-pin JST-XH pool |

### Sub-circuit 2: DRV8874_B — Motor B Driver (7 parts)

> ⚠️ **Rev D/F:** Same corrections as Sub-circuit 1. C26 removed. **VREF → +3.3V** (Rev F). IMODE → GND added.

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| U8 | Motor driver IC — Motor B | DRV8874PWPR | HTSSOP-16 (PWP) | Phase 2 BOM major IC |
| C24 | VM decoupling — HF bypass | 100nF / 50V / X7R | 0603 | 100nF pool |
| C25 | VM decoupling — bulk | 10µF / 50V / X5R | 0805 | 10µF pool |
| ~~C26~~ | ~~VCC bypass~~ | **REMOVED** | — | **Rev D: No external VCC pin on DRV8874. C26 deleted.** |
| C27 | VCP bootstrap cap | 100nF / 50V / X7R | 0603 | 100nF pool — A2: VCP→VM, NOT GND |
| C_CP_B | Charge pump flying cap | 22nF / 50V / X7R | 0603 | Same unique slot as C_CP_A |
| R21 | nFAULT pull-up | 10kΩ / 1% | 0603 | 10kΩ pool — to +3.3V |
| J11 | Motor B output connector | 2-pin JST-XH | Through-hole | 2-pin JST-XH pool |

### Sub-circuit 3: Hall Encoder Inputs (4 parts)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| J13 | Motor A encoder connector | 3-pin JST-XH | Through-hole | 3-pin JST-XH pool |
| J14 | Motor B encoder connector | 3-pin JST-XH | Through-hole | 3-pin JST-XH pool |
| R22 | Encoder A signal pull-up | 10kΩ / 1% | 0603 | 10kΩ pool — to +5V |
| R23 | Encoder B signal pull-up | 10kΩ / 1% | 0603 | 10kΩ pool |

### Sub-circuit 4: TCRT5000L IR Edge Sensors ×3 (12 parts)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| OPT1 | IR edge sensor 1 | TCRT5000L | Leaded TH (off-board) | Phase 3 BOM |
| OPT2 | IR edge sensor 2 | TCRT5000L | Leaded TH (off-board) | Phase 3 BOM |
| OPT3 | IR edge sensor 3 | TCRT5000L | Leaded TH (off-board) | Phase 3 BOM |
| R24 | IR1 LED current limit | 1kΩ | 0603 | 1kΩ pool — I_LED = (5V−1.0V)/1kΩ = **4.0mA** (Rev C: VF corrected 1.2V→1.0V) |
| R25 | IR2 LED current limit | 1kΩ | 0603 | 1kΩ pool |
| R26 | IR3 LED current limit | 1kΩ | 0603 | 1kΩ pool |
| R27 | IR1 collector pull-up | 10kΩ | 0603 | 10kΩ pool — to +3.3V |
| R28 | IR2 collector pull-up | 10kΩ | 0603 | 10kΩ pool — to +3.3V |
| R29 | IR3 collector pull-up | 10kΩ | 0603 | 10kΩ pool — to +3.3V |
| J15 | IR sensor 1 connector | 3-pin JST-XH | Through-hole | 3-pin JST-XH pool |
| J16 | IR sensor 2 connector | 3-pin JST-XH | Through-hole | 3-pin JST-XH pool |
| J17 | IR sensor 3 connector | 3-pin JST-XH | Through-hole | 3-pin JST-XH pool |

> **Collector pull-up to +3.3V rationale (confirmed):** V_CEO of TCRT5000L phototransistor = 70V. ESP32-S3 GPIO abs max = 3.6V. +3.3V pull-up → 3.3V logic directly compatible. Confirmed correct.

### Sub-circuit 5: TSOP38238 IR Receiver (3 parts)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| U9 | IR remote receiver | TSOP38238 | SOP-3 / TH-3 | Phase 3 BOM |
| C28 | TSOP VS bypass — HF | 100nF / 50V / X7R | 0603 | 100nF pool — place ≤1mm from Pin 3 |
| C28B | TSOP VS bypass — bulk | 10µF / 50V / X5R | 0805 | 10µF pool — parallel with C28. Datasheet requires C1 > 0.1µF; 100nF alone sits exactly at boundary. ESP32 BLE bursts (100–250mA) cause real 3.3V rail transients — 10µF bulk satisfies datasheet and suppresses BLE-induced VS ripple. +0 unique values. |

### Sub-circuit 6: WS7040 Blower Control (1 part)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| J12 | Blower PWM signal connector | 2-pin JST-XH | Through-hole | 2-pin JST-XH pool |

### Sub-circuit 7: Status LED Indicators ×4 (8 parts)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| LED1 | Status LED — Red | Red LED | 0603 | Phase 3 LED pool |
| LED2 | Status LED — Orange | Orange LED | 0603 | Phase 3 LED pool |
| LED3 | Status LED — Green | Green LED | 0603 | Phase 3 LED pool |
| LED4 | Status LED — Blue | Blue LED | 0603 | Phase 3 LED pool |
| R30 | LED1 current limit | 180Ω | 0603 | 180Ω pool — I = (3.3−2.0)/180 = 7.2mA (red) |
| R31 | LED2 current limit | 180Ω | 0603 | 180Ω pool — I = (3.3−2.1)/180 = 6.7mA (orange) |
| R32 | LED3 current limit | 180Ω | 0603 | 180Ω pool — I = (3.3−2.1)/180 = 6.7mA (green) |
| R33 | LED4 current limit | 180Ω | 0603 | 180Ω pool — I = (3.3−3.0)/180 = 1.7mA (blue) |

### Sub-circuit 8: CHG_STATUS / DONE_STATUS Indicators — A17 (4 parts)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| LED5 | CHG_STATUS indicator — Red | Red LED | 0603 | Phase 3 LED pool |
| LED6 | DONE_STATUS indicator — Green | Green LED | 0603 | Phase 3 LED pool |
| R34 | LED5 current limit | 180Ω | 0603 | 180Ω pool — 7.2mA ✅ |
| R35 | LED6 current limit | 180Ω | 0603 | 180Ω pool — 6.7mA ✅ |

### Sub-circuit 9: Buzzer Driver (3 parts)

| Ref | Description | Value / Part | Package | Pool / Note |
|---|---|---|---|---|
| BZ1 | Active piezo buzzer | 3–5V active, SMD or TH | SMD or TH | Phase 3 BOM buzzer |
| Q2 | Buzzer low-side MOSFET | AO3400A (N-ch, 30V/5.7A) | SOT-23 | Pin 1=G, Pin 2=S, Pin 3=D. Datasheet verified Rev C. |
| R36 | Q2 gate resistor | 1kΩ | 0603 | 1kΩ pool |

---

## SECTION 2 — NETLIST (Pin-to-Pin, Grouped by Sub-Circuit)

### 2.1 Sub-Circuit 1: DRV8874_A (Motor A)

```
U7.VM             →  +24V             (Pin 11 — only one VM pin on this symbol)
C20.Pin1          →  +24V
C20.Pin2          →  GND
C21.Pin1          →  +24V
C21.Pin2          →  GND

// NO VCC PIN ON DRV8874PWPR. Logic supply derived internally from VM.
// C22 deleted. Do not place or wire C22.

U7.VCP            →  VCP_A_NODE
C23.Pin1          →  VCP_A_NODE
C23.Pin2          →  +24V         ← ⚠ MUST be +24V, NOT GND

U7.EN_IN1         →  PWM_A        (hierarchical label, Input — Pin 1, EN/PH mode: EN = enable/PWM)
U7.PH_IN2         →  DIR_A        (hierarchical label, Input — Pin 2, EN/PH mode: PH = direction)
U7.SLEEP_N        →  nSLEEP_A    (hierarchical label, Input — Pin 3)

U7.FAULT_N        →  FAULT_A_NODE
R20.Pin1          →  +3.3V
R20.Pin2          →  FAULT_A_NODE
FAULT_A           →  FAULT_A_NODE  (hierarchical label, Output)

U7.PMODE          →  GND           (Pin 16 — EN/PH mode)
U7.IPROPI         →  GND           (Pin 6 — current sense unused)
U7.VREF           →  +3.3V         (Pin 5 — Rev F: VREF must be > GND to disable current regulation; §7.3.3.2. GND = I_TRIP 0A = motor dead)
U7.IMODE          →  GND           (Pin 7 — Rev D ADDED: fixed-off-time chopping, Table 6 Quad-Level 1; floating = ERC error)

U7.GND            →  GND           (Pin 15 — logic ground)
U7.PGND           →  GND           (Pin 9 — power/output stage ground; same net as GND in single-ground design)
U7.PAD            →  GND           (Pin 17 — exposed thermal pad; ≥4 vias to GND plane in layout)

U7.OUT1           →  MOTORA_P_NODE  (Pin 8)
U7.OUT2           →  MOTORA_N_NODE  (Pin 10)
J10.Pin1          →  MOTORA_P_NODE
J10.Pin2          →  MOTORA_N_NODE

U7.CPH            →  CPH_A_NODE    (Pin 13)
C_CP_A.Pin1       →  CPH_A_NODE
C_CP_A.Pin2       →  CPL_A_NODE
U7.CPL            →  CPL_A_NODE    (Pin 14)
// C_CP_A = 22nF — DRV8874 datasheet Fig. 33 confirmed.
```

### 2.2 Sub-Circuit 2: DRV8874_B (Motor B)

```
U8.VM             →  +24V             (Pin 11)
C24.Pin1          →  +24V
C24.Pin2          →  GND
C25.Pin1          →  +24V
C25.Pin2          →  GND

// NO VCC PIN. C26 deleted. Do not place or wire C26.

U8.VCP            →  VCP_B_NODE
C27.Pin1          →  VCP_B_NODE
C27.Pin2          →  +24V          ← ⚠ MUST be +24V, NOT GND

U8.EN_IN1         →  PWM_B         (hierarchical label, Input — Pin 1)
U8.PH_IN2         →  DIR_B         (hierarchical label, Input — Pin 2)
U8.SLEEP_N        →  nSLEEP_B     (hierarchical label, Input — Pin 3)

U8.FAULT_N        →  FAULT_B_NODE
R21.Pin1          →  +3.3V
R21.Pin2          →  FAULT_B_NODE
FAULT_B           →  FAULT_B_NODE  (hierarchical label, Output)

U8.PMODE          →  GND           (Pin 16)
U8.IPROPI         →  GND           (Pin 6)
U8.VREF           →  +3.3V         (Pin 5 — Rev F: VREF > GND required to disable current regulation; §7.3.3.2)
U8.IMODE          →  GND           (Pin 7 — Rev D ADDED: fixed-off-time chopping, QL1)

U8.GND            →  GND           (Pin 15)
U8.PGND           →  GND           (Pin 9)
U8.PAD            →  GND           (Pin 17 — thermal pad)

U8.OUT1           →  MOTORB_P_NODE  (Pin 8)
U8.OUT2           →  MOTORB_N_NODE  (Pin 10)
J11.Pin1          →  MOTORB_P_NODE
J11.Pin2          →  MOTORB_N_NODE

U8.CPH            →  CPH_B_NODE    (Pin 13)
C_CP_B.Pin1       →  CPH_B_NODE
C_CP_B.Pin2       →  CPL_B_NODE
U8.CPL            →  CPL_B_NODE    (Pin 14)
```

### 2.3 Sub-Circuit 3: Hall Encoder Inputs

```
J13.Pin1          →  +5V
J13.Pin2          →  GND
J13.Pin3          →  ENC_A_SIG_NODE
R22.Pin1          →  +5V
R22.Pin2          →  ENC_A_SIG_NODE
ENC_A_5V          →  ENC_A_SIG_NODE  (hierarchical label, Output → Sheet 2 U6 B1)

J14.Pin1          →  +5V
J14.Pin2          →  GND
J14.Pin3          →  ENC_B_SIG_NODE
R23.Pin1          →  +5V
R23.Pin2          →  ENC_B_SIG_NODE
ENC_B_5V          →  ENC_B_SIG_NODE  (hierarchical label, Output → Sheet 2 U6 B2)
```

### 2.4 Sub-Circuit 4: TCRT5000L IR Edge Sensors (×3)

```
// SENSOR 1
R24.Pin1          →  +5V
R24.Pin2          →  IR1_LED_NODE
OPT1.A            →  IR1_LED_NODE      (LED anode — upper-right pin, datasheet confirmed)
OPT1.K            →  GND              (LED cathode — lower-right pin)

+3.3V             →  R27.Pin1
R27.Pin2          →  IR1_OUT_NODE
OPT1.C            →  IR1_OUT_NODE      (phototransistor collector — upper-left pin)
OPT1.E            →  GND              (emitter — lower-left pin)
IR_SENS_1         →  IR1_OUT_NODE      (hierarchical label, Output → Sheet 2 GPIO1)

J15.Pin1          →  IR1_LED_NODE
J15.Pin2          →  GND
J15.Pin3          →  IR1_OUT_NODE

// SENSOR 2
R25.Pin1          →  +5V
R25.Pin2          →  IR2_LED_NODE
OPT2.A            →  IR2_LED_NODE
OPT2.K            →  GND
+3.3V             →  R28.Pin1
R28.Pin2          →  IR2_OUT_NODE
OPT2.C            →  IR2_OUT_NODE
OPT2.E            →  GND
IR_SENS_2         →  IR2_OUT_NODE      (hierarchical label, Output → Sheet 2 GPIO2)
J16.Pin1          →  IR2_LED_NODE
J16.Pin2          →  GND
J16.Pin3          →  IR2_OUT_NODE

// SENSOR 3
R26.Pin1          →  +5V
R26.Pin2          →  IR3_LED_NODE
OPT3.A            →  IR3_LED_NODE
OPT3.K            →  GND
+3.3V             →  R29.Pin1
R29.Pin2          →  IR3_OUT_NODE
OPT3.C            →  IR3_OUT_NODE
OPT3.E            →  GND
IR_SENS_3         →  IR3_OUT_NODE      (hierarchical label, Output → Sheet 2 GPIO3)
J17.Pin1          →  IR3_LED_NODE
J17.Pin2          →  GND
J17.Pin3          →  IR3_OUT_NODE
```

### 2.5 Sub-Circuit 5: TSOP38238 IR Receiver

```
U9.OUT (Pin 1)    →  IR_RX_NODE
IR_RX             →  IR_RX_NODE        (hierarchical label, Output → Sheet 2 GPIO21)
U9.GND (Pin 2)    →  GND
U9.VS  (Pin 3)    →  +3.3V
C28.Pin1          →  +3.3V             (100nF HF bypass — place ≤1mm from Pin 3)
C28.Pin2          →  GND
C28B.Pin1         →  +3.3V             (10µF bulk bypass — parallel with C28)
C28B.Pin2         →  GND
// C28 + C28B in parallel: total decoupling >> 0.1µF datasheet minimum.
// C28B added Rev E: datasheet C1 > 0.1µF; BLE burst transients on 3.3V rail justify bulk cap.
```

### 2.6 Sub-Circuit 6: WS7040 Blower Control

```
J12.Pin1          →  GND
J12.Pin2          →  BLOWER_SIG_NODE
PWM_BLOWER        →  BLOWER_SIG_NODE   (hierarchical label, Input — from Sheet 2 GPIO18)
```

### 2.7 Sub-Circuit 7: Status LED Indicators (×4)

```
LED_RED           →  LED1_ANODE_NODE   (hierarchical label, Input — from Sheet 2 GPIO38)
R30.Pin1          →  LED1_ANODE_NODE
R30.Pin2          →  LED1.A
LED1.K            →  GND

LED_ORG           →  LED2_ANODE_NODE   (hierarchical label, Input — from Sheet 2 GPIO39)
R31.Pin1          →  LED2_ANODE_NODE
R31.Pin2          →  LED2.A
LED2.K            →  GND

LED_GRN           →  LED3_ANODE_NODE   (hierarchical label, Input — from Sheet 2 GPIO40)
R32.Pin1          →  LED3_ANODE_NODE
R32.Pin2          →  LED3.A
LED3.K            →  GND

LED_BLU           →  LED4_ANODE_NODE   (hierarchical label, Input — from Sheet 2 GPIO41)
R33.Pin1          →  LED4_ANODE_NODE
R33.Pin2          →  LED4.A
LED4.K            →  GND
```

### 2.8 Sub-Circuit 8: CHG_STATUS / DONE_STATUS — A17

```
+3.3V             →  LED5.A
LED5.K            →  CHG_LED_NODE
R34.Pin1          →  CHG_LED_NODE
R34.Pin2          →  CHG_STATUS_NODE
CHG_STATUS        →  CHG_STATUS_NODE    (hierarchical label, Input — from Sheet 3 CN3704 CHRG)

+3.3V             →  LED6.A
LED6.K            →  DONE_LED_NODE
R35.Pin1          →  DONE_LED_NODE
R35.Pin2          →  DONE_STATUS_NODE
DONE_STATUS       →  DONE_STATUS_NODE   (hierarchical label, Input — from Sheet 3 CN3704 DONE)
```

### 2.9 Sub-Circuit 9: Buzzer Driver

```
BUZZER            →  BUZ_DRIVE_NODE    (hierarchical label, Input — from Sheet 2 GPIO42)
R36.Pin1          →  BUZ_DRIVE_NODE
R36.Pin2          →  Q2.G

Q2.S              →  GND              (AO3400A Pin 2 = Source)
Q2.D              →  BUZ_NEG_NODE     (AO3400A Pin 3 = Drain)
BZ1.Pin2          →  BUZ_NEG_NODE
BZ1.Pin1          →  +5V

// Rev C correction: GPIO42 HIGH → V_GS = 3.3V > V_GS(th) max 1.45V (datasheet confirmed)
// Overdrive margin = 1.85V. Q2 ON → BZ1 energized.
// GPIO42 LOW → V_GS = 0V → Q2 OFF → BZ1 silent.
```

> **No flyback diode on BZ1.** Active piezo buzzers are capacitive loads. If BZ1 is substituted with a magnetic/inductive type at Phase 6 BOM confirmation, add 1N4148 anode→BZ1.Pin2, cathode→+5V. That is +1 unique value; check headroom before committing.

---

## SECTION 3 — HIERARCHICAL LABELS CHECKLIST

| Label | Direction on Sheet 4 | Connects to | Net |
|---|---|---|---|
| `PWM_A` | **Input** | U7.IN1 | PWM_A |
| `DIR_A` | **Input** | U7.IN2 | DIR_A |
| `PWM_B` | **Input** | U8.IN1 | PWM_B |
| `DIR_B` | **Input** | U8.IN2 | DIR_B |
| `nSLEEP_A` | **Input** | U7.nSLEEP | nSLEEP_A |
| `nSLEEP_B` | **Input** | U8.nSLEEP | nSLEEP_B |
| `PWM_BLOWER` | **Input** | J12.Pin2 | BLOWER_SIG_NODE |
| `LED_RED` | **Input** | R30.Pin1 | LED1_ANODE_NODE |
| `LED_ORG` | **Input** | R31.Pin1 | LED2_ANODE_NODE |
| `LED_GRN` | **Input** | R32.Pin1 | LED3_ANODE_NODE |
| `LED_BLU` | **Input** | R33.Pin1 | LED4_ANODE_NODE |
| `BUZZER` | **Input** | R36.Pin1 | BUZ_DRIVE_NODE |
| `CHG_STATUS` | **Input** | R34.Pin2 | CHG_STATUS_NODE |
| `DONE_STATUS` | **Input** | R35.Pin2 | DONE_STATUS_NODE |
| `FAULT_A` | **Output** | FAULT_A_NODE | FAULT_A_NODE |
| `FAULT_B` | **Output** | FAULT_B_NODE | FAULT_B_NODE |
| `ENC_A_5V` | **Output** | ENC_A_SIG_NODE | ENC_A_SIG_NODE |
| `ENC_B_5V` | **Output** | ENC_B_SIG_NODE | ENC_B_SIG_NODE |
| `IR_RX` | **Output** | IR_RX_NODE | IR_RX_NODE |
| `IR_SENS_1` | **Output** | IR1_OUT_NODE | IR1_OUT_NODE |
| `IR_SENS_2` | **Output** | IR2_OUT_NODE | IR2_OUT_NODE |
| `IR_SENS_3` | **Output** | IR3_OUT_NODE | IR3_OUT_NODE |

**Total: 22 labels (14 inputs + 8 outputs)**

---

## SECTION 4 — KICAD 8 ENTRY INSTRUCTIONS

### 4.1 File Setup
Open `WCR_V1_Root.kicad_sch` → double-click Sheet 4 symbol → enters `Motor_Sensing.kicad_sch`. Verify filename in title bar before placing any part.

### 4.2 Annotation
After placing all 49 components, run Tools → Annotate Schematic → "Annotate All Sheets" globally.

### 4.3 Finding Symbols

| Part | KiCad 8 Library Path |
|---|---|
| DRV8874PWPR | `Device:DRV8874PWPR` or search "DRV8874" |
| TCRT5000L | `Sensor_Optical:TCRT5000L` — verify 4 pins: A, K, C, E |
| TSOP38238 | `Device:TSOP382xx` — verify 38kHz variant |
| AO3400A | **`Transistor_FET:AO3400A`** — use specific symbol, not generic NMOS_GSD |
| Active Buzzer | `Device:Buzzer` |
| LED (all colors) | `Device:LED` |
| JST-XH 2-pin | `Connector_JST:JST_XH_B2B-XH-A_1×02` |
| JST-XH 3-pin | `Connector_JST:JST_XH_B3B-XH-A_1×03` |

### 4.4 A2 Anti-Mistake Procedure (C_VCP)
Place DRV8874 first. Wire VCP → local label `VCP_A_NODE`. Place C_VCP. Connect C_VCP Pin1 → `VCP_A_NODE`. Connect C_VCP Pin2 → **global power symbol `+24V`**, NOT GND. Confirm via status bar after placement.

### 4.5 DRV8874 Unused-Pin Handling
**Rev D corrections:**
- **No VCC pin exists.** Do not attempt to wire a VCC pin. Do not place C22 or C26.
- **PMODE → GND** (direct wire, Pin 16) — selects EN/PH control mode
- **IPROPI → GND** (direct wire, Pin 6) — current sense unused
- **VREF → +3.3V** (direct wire, Pin 5) — DRV8874 §7.3.3.2: current regulation is disabled only when IPROPI→GND **AND** VREF>GND. With IPROPI grounded, V_IPROPI=0V, so any VREF>0 keeps the trip comparator from asserting. VREF=GND (Rev D error) forces I_TRIP=0A → both motors current-chop to zero average current and never drive. Corrected Rev F.
- **IMODE → GND** (direct wire, Pin 7) — selects fixed-off-time current chopping with overcurrent auto-retry (Table 6, Quad-Level 1). Was missing from all prior revisions; floating = ERC error. (Note: there is no "voltage PWM / no-regulation" IMODE state — current regulation is always live; it is disabled via VREF/IPROPI, not IMODE.)
- **PGND (Pin 9) → GND net** — connect same as GND (Pin 15) for single-ground design
- No NC flags needed on any named pin since all pins have defined connections.

### 4.6 TCRT5000L — Off-Board DNP and Pin Verification (Rev C updated)
1. Place `Sensor_Optical:TCRT5000L`. Set DNP flag: right-click → Properties → check "Do not populate."
2. Before wiring, hover each pin and confirm function in KiCad status bar:
   - Connect the **A** (anode) pin → R24.Pin2 → IR1_LED_NODE
   - Connect the **K or C** (LED cathode — lower-right physical pin) → GND
   - Connect the **C** (collector — upper-left physical pin) → R27.Pin2 → IR1_OUT_NODE
   - Connect the **E** (emitter) → GND
3. If both cathode and collector show label "C" in KiCad status bar, distinguish by physical position in the symbol. The collector pin is on the phototransistor side; the cathode pin is on the LED side. They occupy opposite sides of the package footprint.
4. Add schematic text note near OPT1/2/3: `C(col)=sig; C(cath)=GND`.

### 4.7 AO3400A Pin Verification (Rev C added)
Place `Transistor_FET:AO3400A`. Confirm in KiCad status bar:
- Pin 1 = G → connects to R36.Pin2
- Pin 2 = S → connects to GND
- Pin 3 = D → connects to BUZ_NEG_NODE

### 4.8 PWR_FLAG Placement
Add one PWR_FLAG per power net on Sheet 4: +24V, +5V, +3.3V, GND.

### 4.9 Global Net Verification — Net Inspector

| Net | Expected connections (approx) |
|---|---|
| `+24V` | U7.VM + U8.VM + C20/21/24/25 + C23.Pin2 + C27.Pin2 + BZ1.Pin1 | ≥10 |
| `+5V` | J13.Pin1 + J14.Pin1 + R24/25/26.Pin1 + BZ1.Pin1 | ≥6 |
| `+3.3V` | R20/21.Pin1 + R27/28/29.Pin1 + R30–35.Pin1 + U9.VS + C28B.Pin1 + U7.VREF + U8.VREF | ≥18 |
| `GND` | All ground returns including U7/U8 GND+PGND+PAD | ≥30 |

### 4.10 ERC Pre-Check List

- [ ] Both C_VCP (C23 and C27) Pin2 → `+24V`, status bar confirmed
- [ ] C22 and C26 NOT placed (no VCC pin on DRV8874 — confirmed Rev D)
- [ ] Both C_CP (C_CP_A and C_CP_B) = **22nF** — verify value in properties
- [ ] CPH/CPL wired: U7.CPH→C_CP_A→U7.CPL; U8.CPH→C_CP_B→U8.CPL
- [ ] Both nFAULT pins have pull-ups (R20, R21) to +3.3V
- [ ] All 22 hierarchical labels placed and case-verified against Section 3 table
- [ ] PMODE → GND on both U7 and U8
- [ ] IPROPI → GND on both U7 and U8
- [ ] VREF → **+3.3V** on both U7 and U8 (Rev F correction — GND forces I_TRIP=0A, motors dead; status bar must read `Net: +3.3V`)
- [ ] IMODE → **GND** on both U7 and U8 (fixed-off-time chopping, Quad-Level 1 — do not leave floating)
- [ ] Both GND (Pin 15) and PGND (Pin 9) connected to GND net on both U7 and U8
- [ ] Both PAD (Pin 17) → GND on both U7 and U8
- [ ] PWR_FLAG on +24V, +5V, +3.3V, GND
- [ ] OPT1/2/3 marked DNP
- [ ] TCRT5000L: cathode→GND (lower-right pin), collector→pull-up (upper-left pin), schematic note added
- [ ] AO3400A Q2: Pin1=G, Pin2=S→GND, Pin3=D→buzzer. Library symbol `Transistor_FET:AO3400A` used.
- [ ] LED polarity correct: anode to drive, cathode to GND

### 4.11 ERC Target
```
Errors:   0
Warnings: 0
```

---

## SECTION 5 — COMPONENT COUNT AND BOM IMPACT SUMMARY

| Sub-Circuit | Parts | Refs |
|---|---|---|
| DRV8874_A | **6** | U7, C20/C21/C23, C_CP_A, R20, J10 (C22 removed Rev D) |
| DRV8874_B | **6** | U8, C24/C25/C27, C_CP_B, R21, J11 (C26 removed Rev D) |
| Hall Encoders | 4 | J13, J14, R22, R23 |
| IR Sensors (×3) | 12 | OPT1–3, R24–29, J15–17 |
| TSOP38238 | 3 | U9, C28, C28B |
| WS7040 Blower | 1 | J12 |
| Status LEDs (×4) | 8 | LED1–4, R30–33 |
| CHG/DONE LEDs | 4 | LED5–6, R34–35 |
| Buzzer Driver | 3 | BZ1, Q2, R36 |
| **TOTAL** | **49** | — |

| Item | Status |
|---|---|
| New unique values added on Sheet 4 | 1 (22nF) |
| Unique count entering Sheet 4 | 45 |
| Unique count exiting Sheet 4 | **46** ✅ |
| Within 32–48 guardrail | ✅ (2 headroom remaining) |
| C22, C26 removed (no VCC pin) | Rev D ✅ |
| Section 8 items resolved | ✅ All 5 items closed |
| Blocking changes remaining | **None** |

---

## SECTION 6 — OPEN ACTIONS STATUS AFTER SHEET 4

| Action | Status | Notes |
|---|---|---|
| A2 | ✅ CLOSED | C_VCP wired VCP→VM. Verify in KiCad status bar. |
| A6 | MEDIUM — open | TPS54331 WEBENCH. Sheet 1 scope. |
| A8 | LOW — Phase 6 | L_CHG sourcing confirm. |
| A9 | HIGH (bench) | CN3704 SW node transient. Phase 8. |
| A14 | ✅ CLOSED | AO3400A V_GS(th) max corrected to 1.45V. Q2 design confirmed. |
| A15 | HIGH — must resolve | CN3704 TSSOP-16 pin numbers. Sheet 3 scope. |
| A16 | MEDIUM — Phase 5 | R_SNS Kelvin routing. Layout constraint. |
| A17 | ✅ CLOSED | LED5/LED6 circuits with 180Ω placed. |
| A18 | MEDIUM — Phase 8 | L_CHG ripple bench verify. |
| A19 | ✅ CLOSED | DRV8874 VREF strapping corrected GND → +3.3V on U7/U8 (Audit Session 4, Rev F). VREF=GND set I_TRIP=0A → motors would not drive. Schematic updated; re-run ERC to confirm 0/0. |
| A_IR_BENCH | LOW — Phase 8 | TCRT5000L edge detection margin on actual glass surface. Bench-verify at Phase 8 step 12. If marginal, evaluate R24/25/26 → 680Ω (check BOM pool first). |

---

## SECTION 7 — DESIGN DECISIONS LOG

| Decision | Choice | Rationale |
|---|---|---|
| DRV8874 logic supply | VM (internal) — no external VCC pin | DRV8874 KiCad symbol confirmed: no VCC pin exists. Internal LDO derives logic supply from VM. C22 and C26 removed. |
| DRV8874 VREF strapping | **+3.3V** | §7.3.3.2: current regulation is disabled only when IPROPI→GND **and** VREF>GND. VREF=GND sets the trip threshold I_TRIP = V_VREF/(R_IPROPI·A_IPROPI) = 0A → H-bridge chops to zero current → both motors dead. Rev D wrongly moved VREF to GND on a datasheet misread; Rev F reverts to +3.3V (the pre-Rev-D value). |
| DRV8874 IMODE strapping | GND | Selects fixed-off-time current chopping + overcurrent auto-retry (Table 6, Quad-Level 1). Was absent from all prior revisions — floating pin → ERC error. Note: IMODE does not have a "regulation-off" state; regulation is disabled via VREF/IPROPI. |
| IR sensor collector pull-up rail | +3.3V | V_CEO = 70V >> 3.3V (datasheet confirmed). ESP32-S3 abs max = 3.6V. +5V pull-up would exceed this. Zero extra parts. |
| IR sensor LED drive current | 4.0mA via 1kΩ from +5V | Within IF max (60mA) with 15× margin. Output V_out logic LOW margin = 62% above V_IL at worst-case CTR. Datasheet verified. |
| Q_BUZ device | AO3400A | V_GS(th) max = 1.45V (datasheet verified). Overdrive margin at 3.3V GPIO = 1.85V. R_DS(on) ≈ 38mΩ. P_Q2 = 61µW at 40mA. Zero thermal concern. Already in BOM. |
| LED indicator resistor value | 180Ω (all 6 LEDs) | 7.2mA max (red). ESP32-S3 GPIO source max = 12mA. Single value simplifies BOM. |
| TSOP38238 supply decoupling | 100nF + 10µF in parallel | Datasheet requires C1 > 0.1µF — 100nF alone sits exactly at boundary. ESP32 BLE radio bursts (100–250mA) create real 3.3V rail transients; TSOP Fig. 7 shows sensitivity degrades above ~100mV AC ripple. 10µF bulk from existing pool costs +0 unique values and properly satisfies the datasheet. Series R1 omitted — EOS risk through clean AMS1117 LDO output is low, and +1 unique value would reduce headroom to 1. |
| WS7040 connector | 2-pin (GND + SIG) | Driver board self-powered at 24V. PCB carries PWM signal + GND reference only. |
| Buzzer flyback diode | None | Active piezo = capacitive load. ⚠ Verify BZ1 type at Phase 6. Magnetic type requires 1N4148 (+1 unique value). |
| C_CP value | 22nF | DRV8874 Fig. 33 confirmed. Rev B correction retained. |
| TCRT5000L pin wiring | Functional labels A/K/C/E per datasheet top-view | Datasheet confirms physical position: collector upper-left, cathode lower-right. Netlist wiring correct. |

---

## SECTION 8 — DATASHEET VERIFICATION STATUS

**All items from Rev B Section 8 are CLOSED.**

| Item | Component | Finding | Verdict |
|---|---|---|---|
| A | AO3400A — SOT-23 pin assignment | Pin1=G, Pin2=S, Pin3=D. Netlist matches exactly. | ✅ CONFIRMED AS-IS |
| B | AO3400A — V_GS(th) max | Datasheet: **1.45V** (not 2.5V as stated in Rev B). Design more robust. A14 corrected throughout. | ❌ CORRECTED — non-blocking, favorable direction |
| C | TCRT5000L — pin assignments | Collector upper-left, cathode lower-right confirmed from top-view. Netlist functional connections correct. KiCad entry procedure updated with pin verification step. | ✅ CONFIRMED AS-IS (with updated entry procedure) |
| D | TCRT5000L — LED forward current at 1kΩ | I_LED = 4.0mA (VF corrected 1.2V→1.0V from Fig 4). IC_min = 400µA > 247µA required. Logic LOW margin = 62%. | ✅ CONFIRMED AS-IS |
| E | TCRT5000L — V_CEO rating | V_CEO = 70V. Pull-up = 3.3V. Margin = 21×. | ✅ CONFIRMED AS-IS |

**No new components added. BOM unique count = 46. Unchanged.**

---

## FINAL READINESS STATEMENT

**Sheet 4 is CLEARED FOR PHASE 5 once ERC is re-run clean.**

Changes carried into Rev D:
1. No VCC pin on DRV8874PWPR. C22 and C26 deleted.
2. IMODE → GND on U7 and U8 (was missing from all prior revisions).
3. Pin labels updated to match KiCad symbol names (EN_IN1, PH_IN2, SLEEP_N, FAULT_N, GND/PGND/PAD).

**Rev F — CRITICAL correction:**
4. VREF → **+3.3V** on U7 and U8. Rev D had wrongly specified VREF → GND, which sets the current-regulation trip to 0 A and prevents both motors from driving (DRV8874 §7.3.3.2). The schematic has been corrected; the pre-Rev-D +3.3V value was right all along.

All 49 components, all 22 hierarchical labels, and all netlist connections are confirmed. **Re-run ERC after the VREF correction.** Target: 0 errors / 0 warnings. Do not advance to Phase 5 layout until ERC is clean.

---

*Document: WCR_Phase4_Sheet4_Motor_Sensing.md*
*Revision: Rev F — 2026-05-26*
*Changes from Rev E: CRITICAL fix — U7/U8 VREF strapping reverted GND → +3.3V (Audit Session 4). VREF=GND forced current-regulation trip to 0 A (DRV8874 §7.3.3.2), preventing motor drive. IMODE rationale corrected (fixed-off-time chopping QL1, not "voltage PWM"). A19 logged CLOSED. Net reassignment only — 0 components, 0 unique values changed. Part count 49, unique values 46 — both unchanged.*
*Status: ✅ VREF corrected in schematic — re-run ERC, target 0/0, before Phase 5 layout.*
