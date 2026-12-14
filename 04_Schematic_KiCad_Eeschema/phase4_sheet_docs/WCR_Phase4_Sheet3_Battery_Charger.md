# WCR Phase 4 — Sheet 3: Battery_Charger
**File:** `Battery_Charger.kicad_sch`
**Functional Block:** CN3704 4S Buck Charger + P-Channel Buck Stage + Loop Compensation + UPS OR-ing Diode + NTC Sense + Status Outputs
**BOM Groups Covered:** Group 5 (CN3704 passives and UPS), partial Group 8 (status LED routing to Sheet 4)
**ERC Status:** ⬜ In progress — CHG_STATUS / DONE_STATUS pairs unresolved until Sheet 4. In-sheet wiring: 0 errors.
**Revision:** 2026-05-20 Rev C — CN3704 TSSOP-16 pinout confirmed from datasheet images. C_VG added (Pin 1 VG bypass). test pin (Pin 10) tied to GND. NC flag on Pin 12. All U5 connections now reference physical pin numbers.

---

## Complete Corrections Log

| ID | Severity | Item | Was | Corrected | Source |
|---|---|---|---|---|---|
| C1 | **CRITICAL** | Q_CHG channel type | AO3400A N-ch | **AO3407A P-ch** | CN3704 DRV drives P-channel gate |
| C2 | **CRITICAL** | R_SNS | 10 mΩ | **100 mΩ** | 10mΩ → 20A charge → battery destroyed |
| C3 | **HIGH** | R_EOC | 47 kΩ | **1 kΩ** | 47kΩ → 39.2% EOC → battery never full |
| C4 | **HIGH** | Loop compensation | "Internal" | **External: C_COM1, R_COM2+C_COM2, C_COM3** | Datasheet p.7 requires 3 external RC networks |
| C5 | **MEDIUM** | C_BOOT_CHG | Listed in BOM | **Deleted** | No BOOT pin on CN3704 |
| C6 | **MEDIUM** | R_BLEED_CHG | Not listed | **Added (20 kΩ)** | P-FET body diode leakage in sleep mode — datasheet p.10 |
| C7 | **CRITICAL** | Pin 1 VG bypass cap | Not listed | **C_VG (100 nF) added** | Pin 1 = VG (internal regulator), not VCC. Must bypass with 100nF between VG and VCC per pin description. Gate driver fails without it. |
| C8 | **HIGH** | test pin (Pin 10) | Not wired | **Tied to GND** | Pin description: "Connected this pin to GND." Not an NC. |
| C9 | **MEDIUM** | NC pin (Pin 12) | Not shown | **NC flag placed** | Pin description: "No Connection" |
| D1–D6 | Various | AO3407A specs | Estimated | **Confirmed from datasheet Rev 5** | V_GS(th) max −2.4V, abs max ±20V, I_D −4.3A, Rds(on) 48mΩ max, P_d 1.4W, Pin1=G/Pin2=S/Pin3=D |

---

## CN3704 TSSOP-16 Pinout (Confirmed — Datasheet p.1 + p.3)

| Pin | Name | Type | Connection |
|---|---|---|---|
| 1 | VG | Internal regulator output | C_VG (100nF) → +24V (VCC) |
| 2 | PGND | Power Ground | GND |
| 3 | GND | Analog Ground | GND |
| 4 | CHRG | Open-drain output | CHG_STATUS hierarchical label → Sheet 4 |
| 5 | DONE | Open-drain output | DONE_STATUS hierarchical label → Sheet 4 |
| 6 | TEMP | NTC input (50µA pull-up) | NTC_NODE (R_NTC_BIAS + J7 Pin3) |
| 7 | EOC | EOC programming | EOC_NODE (R_EOC to GND) |
| 8 | COM1 | Loop compensation 1 | 470pF (C_COM1) to GND |
| 9 | COM2 | Loop compensation 2 | 220nF + 120Ω series (C_COM2 + R_COM2) to GND |
| 10 | test | Test pin | **GND — direct wire, no resistor** |
| 11 | COM3 | Loop compensation 3 | 100nF (C_COM3) to GND |
| 12 | NC | No connection | **NC flag (Q key)** |
| 13 | CSP | Current sense positive | CSP_NODE (L_CHG output / R_SNS high Kelvin pad) |
| 14 | BAT | Current sense negative / battery sense | BAT_OUT_NODE (R_SNS low Kelvin pad / battery+) |
| 15 | VCC | Input power | +24V global power symbol |
| 16 | DRV | P-FET gate drive | Q_CHG Gate (AO3407A Pin 1) |

---

## Components Placed

| Ref | Description | Value / Part | Package | Notes |
|---|---|---|---|---|
| U5 | CN3704 — 4S Li-Ion Buck Charger Controller | Fixed 16.8V CV, 300 kHz, NTC, single P-FET | TSSOP-16 | LCSC C51659 |
| Q_CHG | P-Channel MOSFET — charger buck switch | AO3407A, −30V/−4.3A/Vgs(th) max −2.4V/Rds(on) max 48mΩ | SOT-23 | Pin1=Gate, Pin2=Source, Pin3=Drain |
| D_CHG_CAT | Schottky — catch/freewheeling diode | SS34, 40V/3A | SMA | From pool (same as Sheet 1 D2) |
| D_ORING | Schottky — UPS OR-ing diode | SS54, 40V/5A | SMA | Must be SS54 — SS34 (3A) insufficient at ~4.2A load |
| L_CHG | Shielded charger inductor | 4.7µH, Isat 4.4A — Bourns SRR1260-4R7Y | SMD 12.5×12.5mm | LCSC Extended |
| C_IN_CHG | VCC input bypass | 10µF / 50V / X5R | 0805 | From pool |
| R_BLEED_CHG | VCC sleep-mode bleed | 20kΩ / 1% | 0603 | Parallel with C_IN_CHG — from pool |
| **C_VG** | **VG pin bypass — Pin 1** | **100nF / 50V / X7R** | **0603** | **C7 add: required between VG (Pin1) and VCC (Pin15). From 100nF pool. +0 unique.** |
| C_OUT_CHG | Battery output bypass | 10µF / 50V / X5R | 0805 | From pool |
| C_COM1 | COM1 compensation | 470pF / 50V / X7R | 0603 | New unique value |
| R_COM2 | COM2 compensation series R | 120Ω / 1% | 0603 | New unique value |
| C_COM2 | COM2 compensation series C | 220nF / 50V / X7R | 0603 | New unique value |
| C_COM3 | COM3 compensation | 100nF / 50V / X7R | 0603 | From pool |
| R_SNS | Current sense — Kelvin | 100mΩ / 0.5W | 1206 | C2: was 10mΩ |
| R_EOC | EOC programming | 1kΩ / 1% | 0603 | C3: was 47kΩ — from 1kΩ pool |
| R_NTC_BIAS | NTC parallel bias | 10kΩ / 1% | 0603 | From pool |
| J7 | Battery + NTC connector | 3-pin JST-XH (BAT+, BAT−, NTC) | Through-hole | From pool |

**Sheet 3 component count: 17** *(was 16 — C_VG added, from 100nF pool, +0 unique values)*

---

## BOM Delta — Sheet 3

| Ref | Change | Value | Unique Impact |
|---|---|---|---|
| Q_CHG | SWAP N→P: AO3400A → AO3407A | AO3407A −30V/−4.3A SOT-23 | 0 if AO3400A stays for Q_BUZ; +1 if not (A14) |
| R_SNS | CORRECTED: 10mΩ → 100mΩ | 100mΩ / 0.5W / 1206 | 0 (same slot) |
| R_EOC | CORRECTED: 47kΩ → 1kΩ | 1kΩ / 1% / 0603 | **−1** (47kΩ removed, 1kΩ from pool) |
| C_COM1 | ADDED | 470pF / 50V / X7R / 0603 | **+1** |
| R_COM2 | ADDED | 120Ω / 1% / 0603 | **+1** |
| C_COM2 | ADDED | 220nF / 50V / X7R / 0603 | **+1** |
| C_COM3 | ADDED | 100nF / 50V / X7R / 0603 | 0 (from pool) |
| C_VG | ADDED | 100nF / 50V / X7R / 0603 | 0 (from pool) |
| C_BOOT_CHG | DELETED | — | 0 (pool qty −1) |
| R_BLEED_CHG | ADDED | 20kΩ / 1% / 0603 | 0 (from pool) |

> **Unique count: 45** (42 → −1 R_EOC + 1 C_COM1 + 1 R_COM2 + 1 C_COM2 + 1 AO3407A if applicable = 45). Within 32–48 guardrail ✅

---

## Netlist — Sub-Circuit A: VCC Input + VG Bypass

```
; ── Main input supply ────────────────────────────────────────
U5 Pin 15 (VCC)   →  +24V         [global power symbol — single pin only]
U5 Pin 2 (PGND)   →  GND          [Power Ground]
U5 Pin 3 (GND)    →  GND          [Analog Ground]

; ── C_IN_CHG + R_BLEED_CHG (in parallel) ────────────────────
C_IN_CHG (+)       →  +24V
C_IN_CHG (−)       →  GND
R_BLEED_CHG Pin 1  →  +24V
R_BLEED_CHG Pin 2  →  GND

; ── VG pin bypass — REQUIRED ─────────────────────────────────
; Pin 1 (VG) = internal gate driver voltage regulator output.
; Datasheet pin description: "connect a 100nF capacitor between VG pin and VCC pin."
; Without C_VG: gate driver supply is unbypassed → noisy gate drive → FET switching anomalies.
U5 Pin 1 (VG)     →  VG_NODE      [local net label]
C_VG Pin 1        →  VG_NODE
C_VG Pin 2        →  +24V         [connects VG to VCC per datasheet requirement]

; ── test pin (Pin 10) — tie to GND ───────────────────────────
; Datasheet pin description: "Connected this pin to GND."
; This is NOT an NC pin. Direct wire to GND. No resistor.
U5 Pin 10 (test)  →  GND

; ── NC pin (Pin 12) — no connection ──────────────────────────
; Datasheet: "No Connection." Apply NC flag (Q key).
U5 Pin 12 (NC)    →  NC
```

---

## Netlist — Sub-Circuit B: P-Channel Buck Power Stage

```
; Q_CHG = AO3407A P-ch SOT-23 (confirmed pinout from datasheet)
; Pin 1 (Gate)   → U5 Pin 16 (DRV)
; Pin 2 (Source) → +24V   [P-channel: Source is high-voltage terminal]
; Pin 3 (Drain)  → SW_NODE
;
; Gate drive: V_GS = (24V−8V) − 24V = −8V
; V_GS(th) max = −2.4V → overdrive 5.6V → fully enhanced ✓
; V_GS abs max = ±20V → −8V: 12V margin ✓
; V_DS worst case = 24.5V < 30V abs max ✓

Q_CHG Pin 1 (Gate)    →  U5 Pin 16 (DRV)
Q_CHG Pin 2 (Source)  →  +24V
Q_CHG Pin 3 (Drain)   →  SW_NODE

L_CHG Pin 1   →  SW_NODE
L_CHG Pin 2   →  CSP_NODE      [inductor output — Kelvin high side]

; Catch diode: freewheels inductor when Q_CHG turns OFF
D_CHG_CAT Anode    →  GND
D_CHG_CAT Cathode  →  SW_NODE
```

---

## Netlist — Sub-Circuit C: Current Sense (Kelvin)

```
; I_CH = 200mV / R_CS = 200mV / 0.1Ω = 2.00A ✓
; P_diss = 4 × 0.1 = 0.4W — 1206/0.5W: 1.25× margin ✓
; CSP and BAT traces connect directly to R_SNS pads (no shared vias) — per Figure 4, A16

U5 Pin 13 (CSP)  →  CSP_NODE        [high-side Kelvin — inductor output]
R_SNS Pin 1      →  CSP_NODE
R_SNS Pin 2      →  BAT_OUT_NODE    [low-side Kelvin — battery side]
U5 Pin 14 (BAT)  →  BAT_OUT_NODE
```

---

## Netlist — Sub-Circuit D: Battery Output + NTC + J7

```
C_OUT_CHG (+)    →  BAT_OUT_NODE
C_OUT_CHG (−)    →  GND

J7 Pin 1 (BAT+)  →  BAT_OUT_NODE
J7 Pin 2 (BAT−)  →  GND
J7 Pin 3 (NTC)   →  NTC_NODE

; TEMP pull-up = 50µA internal to CN3704
; R_NTC_BIAS (10kΩ) in parallel with NTC: prevents floating TEMP if NTC wire disconnects
U5 Pin 6 (TEMP)    →  NTC_NODE
R_NTC_BIAS Pin 1   →  NTC_NODE
R_NTC_BIAS Pin 2   →  GND
```

---

## Netlist — Sub-Circuit E: EOC Programming

```
; R_EOC = 1kΩ → I_EOC/I_CH = 9.81% → I_EOC = 196mA ≈ C/10 ✓
; Datasheet: Pin 7 can be connected to GND directly (Rext=0 → 9.17%)
; or via resistor. 1kΩ gives 9.81% — slightly above minimum. ✓

U5 Pin 7 (EOC)  →  EOC_NODE
R_EOC Pin 1     →  EOC_NODE
R_EOC Pin 2     →  GND
```

---

## Netlist — Sub-Circuit F: Loop Compensation

```
; Values fixed by datasheet p.7. All confirmed by pin description table p.3.
; Compensation cap grounds → CN3704 GND/PGND pins (per layout note p.10)

; COM1 (Pin 8): 470pF to GND
U5 Pin 8 (COM1)   →  COM1_NODE
C_COM1 Pin 1      →  COM1_NODE
C_COM1 Pin 2      →  GND

; COM2 (Pin 9): R_COM2 (120Ω) in SERIES with C_COM2 (220nF) to GND
; Order: Pin 9 → R_COM2 → COM2_RC_NODE → C_COM2 → GND. Series — not parallel.
U5 Pin 9 (COM2)   →  COM2_NODE
R_COM2 Pin 1      →  COM2_NODE
R_COM2 Pin 2      →  COM2_RC_NODE
C_COM2 Pin 1      →  COM2_RC_NODE
C_COM2 Pin 2      →  GND

; COM3 (Pin 11): 100nF to GND
U5 Pin 11 (COM3)  →  COM3_NODE
C_COM3 Pin 1      →  COM3_NODE
C_COM3 Pin 2      →  GND
```

---

## Netlist — Sub-Circuit G: UPS OR-ing Diode

```
; D_ORING = SS54 (40V/5A). System load battery-only ~4.2A → SS34 (3A) insufficient.
; Anode → BAT_OUT_NODE, Cathode → +24V
; Normal: reverse biased (V_BAT 14.8–16.8V < 24V rail) → zero current
; Adapter loss: forward biases when +24V < V_BAT − V_D ≈ 14.3V → battery feeds rail

D_ORING Anode    →  BAT_OUT_NODE
D_ORING Cathode  →  +24V
```

---

## Netlist — Sub-Circuit H: Status Outputs to Sheet 4

```
; CHRG (Pin 4) and DONE (Pin 5): open-drain, sink 7–18mA
; LED drive on Sheet 4: +3.3V → LED → 180Ω → label input
; I_LED = (3.3−2.0)/180 = 7.2mA — within sink spec ✓
; Per datasheet: unused output must tie to GND — both used here, no tie needed.

U5 Pin 4 (CHRG)  →  CHG_STATUS   [hierarchical label — Output → Sheet 4]
U5 Pin 5 (DONE)  →  DONE_STATUS  [hierarchical label — Output → Sheet 4]
```

---

## Local Net Labels (Sheet 3 Only)

| Label | Connected To |
|---|---|
| `VG_NODE` | U5 Pin 1 (VG), C_VG Pin 1 |
| `SW_NODE` | Q_CHG Drain, L_CHG Pin 1, D_CHG_CAT Cathode |
| `CSP_NODE` | L_CHG Pin 2, R_SNS Pin 1, U5 Pin 13 (CSP) |
| `BAT_OUT_NODE` | R_SNS Pin 2, U5 Pin 14 (BAT), C_OUT_CHG (+), J7 Pin 1, D_ORING Anode |
| `NTC_NODE` | U5 Pin 6 (TEMP), R_NTC_BIAS Pin 1, J7 Pin 3 |
| `EOC_NODE` | U5 Pin 7 (EOC), R_EOC Pin 1 |
| `COM1_NODE` | U5 Pin 8 (COM1), C_COM1 Pin 1 |
| `COM2_NODE` | U5 Pin 9 (COM2), R_COM2 Pin 1 |
| `COM2_RC_NODE` | R_COM2 Pin 2, C_COM2 Pin 1 |
| `COM3_NODE` | U5 Pin 11 (COM3), C_COM3 Pin 1 |

---

## Hierarchical Labels — Exports from Sheet 3

| Label | Type | From | To |
|---|---|---|---|
| `CHG_STATUS` | Output | U5 Pin 4 (CHRG) | Sheet 4 — red LED (charging active) |
| `DONE_STATUS` | Output | U5 Pin 5 (DONE) | Sheet 4 — green LED (charge complete) |

---

## KiCad 8 Notes

### U5 Symbol Sourcing (A15 CLOSED)
Physical pinout confirmed from datasheet p.1 and p.3. EasyEDA C51659 symbol should match. Verify the following before placing:
- Pin 1 = VG (not VCC — this is the most likely error in third-party symbols)
- Pin 10 = test (must be wired to GND in symbol, not left as passive)
- Pin 12 = NC
- Pin 15 = VCC (single pin)
- Pin 16 = DRV

### AO3407A SOT-23 Pinout (Confirmed)
Pin 1 = Gate, Pin 2 = Source, Pin 3 = Drain — from AO3407A datasheet p.1.
KiCad footprint: `Package_TO_SOT_SMD:SOT-23`

### C_VG Placement
Place C_VG as close as possible to U5 Pin 1 (VG) with the ground return via connecting directly to U5 Pin 2 (PGND) or Pin 3 (GND). Do not route the return through system ground pour first.

### Schematic Text Annotations (On-Canvas)

```
[Near U5 Pin 1 / C_VG]
"Pin 1 = VG (internal gate driver regulator).
 C_VG (100nF) required between VG and VCC.
 ⚠️ NOT VCC — missing cap = noisy gate drive."

[Near U5 Pin 10]
"Pin 10 = test. Tie directly to GND.
 ⚠️ Not an NC pin."

[Near Q_CHG]
"AO3407A P-ch SOT-23: Pin1=G, Pin2=S, Pin3=D
 Vgs_on=−8V | Vgs(th)max=−2.4V | Vgs_abs_max=±20V ✓
 ⚠️ N-channel = charger never turns on"

[Near R_SNS]
"R_SNS=100mΩ → I_CH=2A ✓  Kelvin sense required.
 ⚠️ 10mΩ = 20A → battery destroyed"

[Near R_EOC]
"R_EOC=1kΩ → I_EOC=196mA=C/10 ✓
 ⚠️ 47kΩ = 784mA EOC → battery never full"

[Near compensation]
"COM1 (Pin8): 470pF to GND
 COM2 (Pin9): 120Ω + 220nF series to GND
 COM3 (Pin11): 100nF to GND
 Fixed values — do not substitute"

[Near D_ORING]
"D_ORING=SS54 (5A). Anode→BAT+, Cathode→+24V.
 ⚠️ SS34 (3A) insufficient — battery-only ~4.2A"
```

---

## Open Actions

| Action | Status | Notes |
|---|---|---|
| A4 — R_SNS Kelvin | ✅ Done | 100mΩ, kelvin wiring confirmed. A16 Phase 5. |
| A5 — D_ORING direction | ✅ Done | Anode→BAT, Cathode→+24V. SS54 confirmed. |
| A15 — CN3704 pinout | ✅ CLOSED | Confirmed from datasheet images. All 16 pins mapped. |

| # | Action | Severity | Target |
|---|---|---|---|
| A14 | If AO3400A not used for Q_BUZ on Sheet 4: remove → unique count 45→44. | LOW | Sheet 4 |
| A16 | R_SNS Kelvin routing: differential pair directly to pads. Phase 5 layout. | MEDIUM | Phase 5 |
| A17 | Sheet 4: CHG_STATUS + DONE_STATUS LEDs. +3.3V→LED→180Ω→input. From pool. | MEDIUM | Sheet 4 |
| A18 | L_CHG ripple: peak 3.78A vs Isat 4.4A (1.16× margin). Bench-verify Phase 8. | MEDIUM | Phase 8 |
| A9 | Scope SW node at first power-on. V_pk > 30V → swap Q_CHG to higher-voltage P-FET. | HIGH (verify) | Phase 8 |

---

## Engineering Notes

**VG Pin Bypass:**
VG (Pin 1) is the output of an internal low-dropout linear regulator that powers the gate driver. It is pre-charged from VCC at startup. The 100nF cap (C_VG) is required to stabilize this internal rail against gate drive switching transients. The capacitor connects VG to VCC, not VG to GND — this is a supply bypass, not a decoupling cap to ground.

**Confirmed Absolute Maximum Ratings (Datasheet p.3):**
- VCC, CHRG, DONE to GND: −0.3V to 30V → our +24V input: 6V of headroom ✓
- VG, DRV to GND: 8V max → VG internally regulated, DRV clamps 8V below VCC ✓
- CSP, BAT to GND: −0.3V to 28V → battery max 16.8V: 11.2V of headroom ✓

**AO3407A Power Dissipation (confirmed from datasheet):**
P_d = (16.8/24) × 0.035 × 4 = **0.098W** | P_d max SOT-23 = 1.4W → 7% utilization ✓

**Charge Current:** I_CH = 200mV / 100mΩ = **2.00A** ✓

**EOC Current:** I_EOC = 9.81% × 2A = **196mA ≈ C/10** ✓

**Inductor Ripple (A18):** ΔI_L = 3.56A_pp → peak 3.78A vs Isat 4.4A → 1.16× margin. Bench-verify.

---

*Deliverable: WCR_Phase4_Sheet3_Battery_Charger.md*
*Revision: Rev C 2026-05-20 — CN3704 pinout confirmed; C_VG added; test pin tied to GND; NC flag on Pin 12; all U5 connections reference physical pin numbers*
*ERC Status: ⬜ In-sheet wiring complete — full ERC after Sheet 4*
*A15: ✅ CLOSED*
*References: CN3704 Rev 1.2 (Consonance Electronics); AO3407A Rev 5 (Alpha & Omega Semiconductor)*
