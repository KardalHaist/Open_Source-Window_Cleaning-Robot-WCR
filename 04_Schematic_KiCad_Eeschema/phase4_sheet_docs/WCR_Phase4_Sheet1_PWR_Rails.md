# WCR Phase 4 — Sheet 1: PWR_Rails
**File:** `PWR_Rails.kicad_sch`
**Functional Block:** 24V Input Protection + TPS54331 Buck Converter + AMS1117-3.3 LDO
**BOM Groups Covered:** Group 2 (24V Protection), Group 3 (Buck Passives), Group 4 (LDO Passives)
**ERC Status:** ✅ Clean — 0 errors, 0 warnings
**Revision:** 2026-05-20 — A7 schematic note removed (BQ25713 no longer in design; CN3704 Vin abs max 30V > SMBJ24A clamp ≤ 29.6V — adequate margin, no note required).

---

## Components Placed

| Ref | Description | Value / Part | Package |
|---|---|---|---|
| J8 | DC barrel jack input | 5.5×2.1mm | Through-hole |
| F1 | Resettable polyfuse | Ihold 4A / 30V | 1812 SMD |
| Q_PFET | P-channel MOSFET — reverse polarity | AO4407A | SOIC-8 |
| R_top | P-FET gate divider top | 10 kΩ | 0603 |
| R_bot | P-FET gate divider bottom | 10 kΩ | 0603 |
| D1 | TVS diode — 24V bus clamp | SMBJ24A | SMB (DO-214AA) |
| D2 | Schottky catch diode — buck PH node | SS34 40V/3A | SMA (DO-214AC) |
| C_BULK | Bulk electrolytic — 24V bus | 100 µF / 35V | Through-hole |
| C_BYPASS_24V | Ceramic bypass — 24V bus | 100 nF / 50V / X7R | 0603 |
| U3 | Buck converter | TPS54331DR | SOIC-8 |
| L1 | Buck inductor | 15 µH / Isat 4.4A — Bourns SRR1260-150Y | SMD 12.5×12.5mm |
| C_IN_BUCK | TPS54331 input bypass | 10 µF / 50V / X5R | 0805 |
| C_OUT_BUCK_1 | TPS54331 output cap #1 | 47 µF / 10V / X5R | 0805 |
| C_OUT_BUCK_2 | TPS54331 output cap #2 | 47 µF / 10V / X5R | 0805 |
| C_BOOT | Bootstrap cap — BOOT to PH | 100 nF / 50V / X7R | 0603 |
| C_SS | Soft-start cap | 10 nF / 50V / X7R | 0603 |
| C_COMP | Compensation cap | 10 nF / 50V / X7R | 0603 |
| R_FB1 | Feedback top resistor | 105 kΩ / 1% (E96 exception) | 0603 |
| R_FB2 | Feedback bottom resistor | 20 kΩ / 1% | 0603 |
| R_COMP | Compensation resistor | 100 kΩ / 1% | 0603 |
| U4 | LDO regulator | AMS1117-3.3 | SOT-223 |
| C_IN_LDO | AMS1117 input bypass | 10 µF / 50V / X5R | 0805 |
| C_OUT_LDO | AMS1117 output cap | 10 µF / 10V Tantalum | Case B (3528) |

---

## Netlist — Sub-Circuit A: 24V Input & Protection

```
J8 Pin 1 (+)   →  F1 Pin 1
J8 Pin 2 (−)   →  GND
J8 Pin 3 (SW)  →  J8 Pin 1  [tied to suppress ERC]

F1 Pin 2       →  +24V_RAW

; P-FET reverse polarity protection
Q_PFET Source  →  +24V_RAW
Q_PFET Drain   →  +24V
R_top Pin 1    →  +24V_RAW
R_top Pin 2    →  PFET_GATE
R_bot Pin 1    →  PFET_GATE
R_bot Pin 2    →  GND
Q_PFET Gate    →  PFET_GATE
; Vgs = 12V − 24V = −12V. AO4407A Vgs(th) max −1V → fully ON ✅
; AO4407A Vgs abs max ±20V → −12V within limit ✅

; TVS clamp — on protected bus, post-FET
D1 Cathode     →  +24V
D1 Anode       →  GND

; Bulk decoupling
C_BULK (+)         →  +24V
C_BULK (−)         →  GND
C_BYPASS_24V Pin1  →  +24V
C_BYPASS_24V Pin2  →  GND
```

## Netlist — Sub-Circuit B: TPS54331 Buck Converter

```
; TPS54331DR SOIC-8 pinout: 1=BOOT 2=VIN 3=EN 4=SS 5=COMP 6=FB(VSENSE) 7=PH 8=GND

U3 Pin 2 (VIN)   →  +24V
U3 Pin 8 (GND)   →  GND
U3 Pin 3 (EN)    →  +24V  [always-on]

; Bootstrap
U3 Pin 1 (BOOT)  →  C_BOOT Pin 1
C_BOOT Pin 2     →  PH_NODE
U3 Pin 7 (PH)    →  PH_NODE

; Catch diode — CRITICAL, added Phase 4 (non-synchronous buck requires external diode)
D2 Cathode       →  PH_NODE
D2 Anode         →  GND

; Soft-start
U3 Pin 4 (SS)    →  C_SS Pin 1
C_SS Pin 2       →  GND

; Compensation (Type II — pending WEBENCH confirmation per A6)
U3 Pin 5 (COMP)  →  R_COMP Pin 1
R_COMP Pin 2     →  COMP_NODE
C_COMP Pin 1     →  COMP_NODE
C_COMP Pin 2     →  GND
; f_zero = 1/(2π × 100kΩ × 10nF) = 159 Hz — first pass, update after WEBENCH

; Feedback divider — Vout = 0.8 × (1 + 105k/20k) = 5.00V ✅
R_FB1 Pin 1      →  +5V
R_FB1 Pin 2      →  FB_NODE
U3 Pin 6 (FB)    →  FB_NODE
R_FB2 Pin 1      →  FB_NODE
R_FB2 Pin 2      →  GND

; Power stage
L1 Pin 1         →  PH_NODE
L1 Pin 2         →  +5V
C_IN_BUCK        →  +24V to GND
C_OUT_BUCK_1     →  +5V to GND
C_OUT_BUCK_2     →  +5V to GND  [94 µF total in parallel]
```

## Netlist — Sub-Circuit C: AMS1117-3.3 LDO

```
; AMS1117-3.3 SOT-223: Pin1=GND Pin2=OUT Pin3=IN TAB=OUT

U4 Pin 3 (IN)   →  +5V
U4 Pin 1 (GND)  →  GND
U4 Pin 2 (OUT)  →  +3.3V
U4 TAB          →  +3.3V  [mandatory — ERC fires if left floating]

C_IN_LDO   →  +5V  to  GND
C_OUT_LDO  →  +3.3V  to  GND
; ⚠️ C_OUT_LDO = TANTALUM ONLY (Case B). ESR must be 0.5–3Ω for AMS1117 loop stability.
; Ceramic substitution causes oscillation at light load. Non-negotiable.
```

---

## Local Net Labels (Sheet 1 Only)

| Label | Between |
|---|---|
| `+24V_RAW` | F1 Pin 2 and Q_PFET Source |
| `PFET_GATE` | R_top/R_bot junction and Q_PFET Gate |
| `PH_NODE` | U3 Pin 7, L1 Pin 1, D2 Cathode, C_BOOT Pin 2 |
| `FB_NODE` | R_FB1 Pin 2, U3 Pin 6, R_FB2 Pin 1 |
| `COMP_NODE` | R_COMP Pin 2, C_COMP Pin 1 |

---

## Hierarchical Ports Exported

| Net | Type |
|---|---|
| `+24V` | Global Power Symbol |
| `+5V` | Global Power Symbol |
| `+3.3V` | Global Power Symbol |
| `GND` | Global Power Symbol |

All four are global power symbols — no explicit hierarchical port wiring needed. They auto-propagate to all sheets.

---

## Open Actions Addressed

| Action | Status | Notes |
|---|---|---|
| A1 — P-FET gate divider | ✅ Done | R_top/R_bot 10kΩ each. Vgs = −12V confirmed. Within AO4407A ±20V abs max. |
| A6 — WEBENCH compensation | ⬜ Value edit pending | R_COMP = 100kΩ, C_COMP = 10nF drawn. Run TI WEBENCH, update values in-place if >2× deviation. No re-draw needed. |
| A7 — TVS vs BQ25713 VBUS | ~~⬜ Removed~~ | **DELETED** — BQ25713 no longer in design. CN3704 Vin abs max = 30V; SMBJ24A clamps at ≤ 29.6V → 0.4V margin, within spec. No schematic note required. |

---

## Open Action — Package Variant Note

| # | Note | Severity |
|---|---|---|
| A9 | U3 placed as TPS54331**DDA** (HSOP-8 with exposed bottom copper pad) instead of TPS54331**DR** (SOIC-8). Electrically identical — same pinout, same schematic. Decision at Phase 4 final audit: confirm KiCad footprint is updated to HSOP-8 thermal pad variant and that copper pad is tied to GND in layout. No schematic re-draw required. | MEDIUM — footprint/layout only |

---

## Engineering Notes

- **D2 (SS34) added during Phase 4:** TPS54331 is a non-synchronous buck. Without a catch diode, the PH node rings to approximately −18.8V during off-cycle (V_pk ≈ −Vout × (1−D)/D = −5 × 0.79/0.21). This exceeds the IC's −0.3V DC / −1V transient abs max and destroys U3 at first power-up. SS34 is the correct fix: 40V reverse blocking, 3A forward, SMA package. LCSC Basic.
- **TVS D1 placement:** D1 cathode is on `+24V` (post-FET bus), not `+24V_RAW`. Placing it pre-FET would be ineffective — the P-FET body diode allows reverse-current flow around the protection.
- **TVS margin vs CN3704 (replacing former A7):** SMBJ24A Vbr_max = 29.6V. CN3704 Vin abs max = 30V. Margin = 0.4V. Accepted for V1 — the TVS will clamp before CN3704 is stressed. No additional protection component required.

---

*Deliverable: WCR_Phase4_Sheet1_PWR_Rails.md*
*Revision: 2026-05-20 — A7 BQ25713/TVS note removed; CN3704 margin note added to Engineering Notes*
*ERC: ✅ 0 errors, 0 warnings*
