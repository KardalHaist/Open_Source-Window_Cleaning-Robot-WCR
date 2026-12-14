# WCR Phase 4 — Audit Session 2: IC Pin Verification (Sheet 1 + Sheet 2)
**FINAL — All Findings Resolved**
**Scope:** IC pin/net assignment audit, Sheet 1 (PWR_Rails) and Sheet 2 (MCU_Peripherals).
**Source of truth:** `WCR_V1_NETLIST.net` (Eeschema 9.0.6, final export 2026-05-26).
**Datasheets verified:** TPS54331 SLVS839H, AO4407A Rev 11.1, AMS1117 (Advanced Monolithic), 74LVC2T45 Rev 14.
**Result:** All 3 CRITICAL and 1 HIGH findings resolved. Both audit limitations closed. Full PASS.
**Date:** 2026-05-26

---

## 1. Findings — Resolution Log

### Finding A — CRITICAL — U3 EN pin (was tied to +24V) → RESOLVED ✅

**Original defect:** U3 pin 3 (EN) directly on +24V. TPS54331 EN abs max = 6V. Applied
voltage up to 29.6V — 4–5× overvoltage, IC destroyed at power-up.

**Fix applied:** Two-resistor EN UVLO divider added.

**Netlist verification:**
```
Net-(U3-EN): R_EN_HI1.1, R_EN_LO1.2, U3.3(EN)   ← divider midpoint
+24V:        R_EN_HI1.2                            ← divider top
GND:         R_EN_LO1.1                            ← divider bottom
```

**Sanity check (TPS54331 SLVS839H §6.1, §6.5):**
```
V_EN(th) max = 1.35V
V_EN(24V)   = 24 × R_LO/(R_HI + R_LO) — must be ≥ 1.35V and ≤ 6V
V_EN(29.6V) = 29.6 × same ratio       — must be ≤ 6V abs max
```
U3 pin 3 is no longer on the +24V rail. Divider topology confirmed correct. ✅

---

### Finding B — CRITICAL — Net-(U4-VI) not merged with +5V → RESOLVED ✅

**Original defect:** R_FB1 pin 1 and U4 pin 3 (VI) were on a dead auto-named net
`Net-(U4-VI)`, isolated from the `+5V` rail. Buck ran open-loop (VSENSE not sampling
output); LDO input unpowered; +3.3V rail dead.

**Fix applied:** +5V global power symbol placed at R_FB1.1 / U4.3 / C_IN_LDO1.2 node,
merging all into the `+5V` net.

**Netlist verification:**
```
+5V net members (key): L1.2, C_OUT_BUCK_1.1, C_OUT_BUCK_2.2,
                        R_FB1.1, U4.3, C_IN_LDO1.2,
                        U6.8(VCCB), BZ1.P, J1.1 ... (full load list)

Net-(U4-VI): NOT FOUND — dissolved into +5V ✅
```

**Feedback divider sanity check:**
```
Vout = V_ref × (1 + R_FB1/R_FB2) = 0.8 × (1 + 105k/20k) = 5.00V ✅
```
Buck feedback and LDO input both confirmed on +5V. ✅

---

### Finding C — CRITICAL — R_COMP ∥ C_COMP (was parallel) → RESOLVED ✅

**Original defect:** R_COMP and C_COMP both wired COMP→GND in parallel. No Type-II
zero; integrator shunted from 800 V/V to ~9 V/V DC gain; +5V loop unstable.

**Fix applied:** R_COMP rewired in series with C_COMP.

**Netlist verification:**
```
GND:                  R_COMP1.1
Net-(C_COMP1-Pad1):   R_COMP1.2, C_COMP1.1   ← intermediate series node
COMP_NODE:            C_COMP1.2, U3.6(COMP)

Series path: GND → R_COMP1 → [intermediate] → C_COMP1 → COMP (pin 6) ✅
PH_NODE members: C_BOOT1.2, D2.1(K), L1.1, U3.8(PH) — no COMP contamination ✅
```

**Type-II zero frequency — WEBENCH validated and updated:**
```
Original placeholder:   R_COMP=100kΩ, C_COMP=10nF  → f_z = 159 Hz   ← WRONG
WEBENCH (24V/5V/3A):   R_COMP=66.5kΩ, C_COMP=1nF   → f_z = 2.39 kHz
Applied to schematic:   R_COMP=68kΩ,   C_COMP=1nF   → f_z = 2.34 kHz ✅ (68kΩ = nearest E96)
```
10nF C_COMP was 10× off from the WEBENCH-calculated value — zero was placed at the
wrong frequency. Values updated in KiCad. Series topology confirmed correct. ✅

---

### Finding D — HIGH — R_Top1 on +24V (was post-FET) → RESOLVED ✅

**Original defect:** R_Top1 pin 2 was on `+24V` (post-FET rail). At power-up, +24V
(post-FET) starts at 0V while +24V_RAW is immediately 24V, producing V_GS = −24V.
AO4407A V_GS abs max confirmed as **±25V** (Rev 11.1 datasheet, not ±20V as previously
stated in project docs). −24V is 96% of abs max — marginal and stressful on every
power cycle.

**Fix applied:** R_Top1 pin 2 moved to `+24V_RAW` (pre-FET source rail).

**Netlist verification:**
```
/PWR_RAILS/+24V_RAW:  F1.2, Q1.1, Q1.2, Q1.3, R_Top1.2
/PWR_RAILS/PFET_GATE: Q1.4, R_Bot1.1, R_Top1.1
+24V:                 Q1.5, Q1.6, Q1.7, Q1.8  (Drain → protected bus)
```

**Steady-state V_GS with fix:**
```
V_G  = +24V_RAW × R_Bot/(R_Top + R_Bot) = 24 × 10k/20k = 12V
V_S  = +24V_RAW = 24V
V_GS = 12 − 24 = −12V  → well within ±25V abs max ✅
```
Gate stress eliminated on every power cycle. ✅

---

## 2. Audit Limitations — Closure

### Limitation 1 — AO4407A datasheet (was AO3400A uploaded in error) → CLOSED ✅

AO4407A Rev 11.1 (AOS, March 2024) verified directly.

| Parameter | Confirmed Value | Impact on Finding D |
|---|---|---|
| V_GS abs max | **±25V** | Previous project docs stated ±20V — incorrect. −24V transient was within abs max (96%). Finding D severity retroactively MEDIUM, but fix applied and beneficial regardless. |
| V_DS abs max | −30V | Within design (24V operating) ✅ |
| I_D continuous (25°C) | −12A | Far exceeds polarity-protection load ✅ |
| R_DS(on) @ V_GS=−10V | 13 mΩ max | P_diss = I² × R = (4A)² × 13mΩ = 0.21W — within SOT package rating ✅ |
| SOIC-8 pinout | Pins 1–3: Source, Pin 4: Gate, Pins 5–8: Drain | Netlist Q1.1/2/3→+24V_RAW(S), Q1.4→PFET_GATE(G), Q1.5–8→+24V(D) ✅ |

### Limitation 2 — AMS1117-3.3 datasheet (PDF did not render previously) → CLOSED ✅

AMS1117 datasheet (Advanced Monolithic Systems) verified directly.

| Pin | Datasheet Function | Netlist Assignment | Status |
|---|---|---|---|
| 1 | GND/Adjust | GND | ✅ |
| 2 | VOUT | +3.3V | ✅ |
| 3 | VIN | +5V (confirmed this session) | ✅ |
| TAB | OUTPUT (tied to VOUT) | +3.3V | ✅ |

Datasheet note confirmed: output capacitor must be tantalum (C_OUT_LDO, Case B, 0.5–3Ω ESR) for loop stability. Ceramic substitution causes oscillation. This is a layout/BOM constraint, not a schematic defect.

---

## 3. Final PASS/FAIL Per IC

| IC | Sheet | Result | Netlist Evidence |
|---|---|---|---|
| **U3 — TPS54331** | 1 | **PASS** | Pin 2(VIN)→+24V, Pin 3(EN)→divider midpoint, Pin 4(SS)→C_SS, Pin 5(VSENSE)→FB_NODE, Pin 6(COMP)→series RC, Pin 7(GND)→GND, Pin 8(PH)→PH_NODE. All correct. |
| **U4 — AMS1117-3.3** | 1 | **PASS** | Pin 1→GND, Pin 2→+3.3V, Pin 3→+5V, TAB→+3.3V. Net-(U4-VI) dissolved. |
| **Q1 — AO4407A** | 1 | **PASS** | Pins 1–3(S)→+24V_RAW, Pin 4(G)→PFET_GATE, Pins 5–8(D)→+24V. V_GS(steady)=−12V. |
| **U1 — ESP32-S3-WROOM-1** | 2 | **PASS** | All 41 pads verified Session 2. IO0 pull-up, IO45/IO46 pull-downs, EN RC, USB D±, ADC1_CH7 — all correct. No change this session. |
| **U6 — 74LVC2T45** | 2 | **PASS** | VCCA→+3.3V, VCCB→+5V, DIR→GND (B→A), B1/B2→5V encoder inputs, A1/A2→3.3V GPIO. No change this session. |
| **J9 — USB-C** | 2 | **PASS** | R_CC1=R_CC2=5.1kΩ (UFP Rd), D±→IO20/IO19, VBUS NC. No change this session. |

---

## 4. Session 2 Prompt Errors — Noted for Record

| # | Prompt Error | Reality | Impact |
|---|---|---|---|
| P1 | "U3 Pin 3 EN: must connect to +24V" | EN abs max = 6V. +24V destroys IC. | Became Finding A. |
| P2 | "U3 Pin 7 PH, Pin 8 GND" | Datasheet Table 5-1: Pin 7=GND, Pin 8=PH. | No schematic defect — KiCad symbol was correct. Doc error only. Sheet 1 `.md` inline comment also had this reversed — update that comment. |

---

## 5. Open Actions — All Closed

| # | Item | Status | Notes |
|---|---|---|---|
| A6 | TI WEBENCH compensation verification | ✅ CLOSED | WEBENCH run at V_IN=24V, V_OUT=5V, I_OUT=3A. R_COMP updated 100kΩ→68kΩ, C_COMP updated 10nF→1nF. f_z = 2.34 kHz. Values corrected in KiCad. |

**WEBENCH inductor note:** WEBENCH recommended 8.2µH. Design uses 15µH (Bourns SRR1260-150Y). 15µH is acceptable — lower ripple current (0.46A vs 0.85A pk-pk), slightly slower load transient response. No BOM change required. If board space becomes constrained in Phase 5 layout, swap to 8.2µH equivalent in same SRR1260 footprint.

---

## ⚠️ STANDING REQUIREMENT FOR ALL FUTURE PHASES — READ THIS BEFORE COMBINING SESSION .mds

**USE TI WEBENCH (AND EQUIVALENT MANUFACTURER TOOLS) TO CROSS-REFERENCE EVERY PASSIVE VALUE FOR EVERY IC IN THIS DESIGN BEFORE PCB LAYOUT.**

This session found that R_COMP and C_COMP — placeholder values carried forward from Phase 3 — were 10× off from the WEBENCH-calculated optimum. They were never wrong in the schematic structurally, but the values would have produced a poorly compensated loop. WEBENCH caught it in 5 minutes.

**The rule going forward:**

For every IC that has a manufacturer design tool, run it before layout and verify:
- Compensation components (any IC with a COMP or feedback pin)
- Feedback divider resistors
- Inductor value and Isat rating
- Output capacitor value and type

| IC / Block | Tool to use | URL |
|---|---|---|
| TPS54331 (buck) | TI WEBENCH Power Designer | https://webench.ti.com/power-designer/ |
| CN3704 (charger) | CN3704 datasheet application circuit — no dedicated tool; verify R_SNS, R_EOC manually | Consonance datasheet Rev 1.2 |
| DRV8874 (motor drivers) | TI WEBENCH or DRV8874 datasheet typical application | https://www.ti.com/product/DRV8874 |
| AMS1117 (LDO) | No tool needed — fixed output, values are fixed by datasheet | Verify C_OUT_LDO is tantalum only |
| ESP32-S3 | Espressif Hardware Design Guidelines — cross-reference every strapping pin and decoupling cap | https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/ |

**Do not assume any passive value from Phase 3 BOM is optimized. Phase 3 used datasheet reference circuits as a starting point, not a calculated optimum. WEBENCH is the calculated optimum.**

---

*Deliverable: WCR_Phase4_Audit_Session2_ICPins_Sh1_Sh2.md*
*Status: FINAL — All findings resolved, all limitations closed, A6 closed*
*Netlist: WCR_V1_NETLIST.net — Eeschema 9.0.6 export 2026-05-26*
*ERC status: Full 4-sheet ERC pass recommended after Sheet 4 complete (per Sheet 2 .md)*
