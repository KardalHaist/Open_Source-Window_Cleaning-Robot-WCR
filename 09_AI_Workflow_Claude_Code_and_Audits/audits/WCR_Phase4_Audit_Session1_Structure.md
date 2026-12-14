# WCR Phase 4 — Audit Session 1: Structure Audit

**Scope:** Tiers 0, 1, 6 — ERC baseline, cross-sheet hierarchical label integrity, functional block completeness.
**Source of truth:** `WCR_V1_NETLIST.net` (exported Eeschema 9.0.6, 2026-05-22) + 5 `.kicad_sch` files.
**Audit date:** 2026-05-22

---

## TIER 0 — ERC Baseline / Net Existence

Global power nets — all present, exact case:

| Net | Status | Node count |
|---|---|---|
| `+24V` | ✅ present | 26 |
| `+5V` | ✅ present | 16 |
| `+3.3V` | ✅ present | 17 |
| `GND` | ✅ present | 86 |

All 22 cross-sheet hierarchical label nets present in netlist by exact name (case-sensitive):
`ENC_A_5V`, `ENC_B_5V`, `PWM_A`, `DIR_A`, `PWM_B`, `DIR_B`, `FAULT_A`, `FAULT_B`, `nSLEEP_A`, `nSLEEP_B`, `PWM_BLOWER`, `IR_RX`, `LED_RED`, `LED_ORG`, `LED_GRN`, `LED_BLU`, `BUZZER`, `IR_SENS_1`, `IR_SENS_2`, `IR_SENS_3`, `CHG_STATUS`, `DONE_STATUS`.

No absent nets. No case variants (`+3V3`, lowercase `gnd`, etc.) detected. No named net with a single dangling node.

**TIER 0 — PASS**

---

## TIER 1 — Cross-Sheet Hierarchical Label Integrity

All 22 labels: appear in exactly 2 schematic files, direction type consistent with the Session_Starter cross-sheet index (origin sheet = `output`, destination sheet = `input`), and connect to the netlist pin/ref specified by the GPIO map.

| Label | Sheets (shape) | Netlist connection | Index match |
|---|---|---|---|
| ENC_A_5V | Motor(out) / MCU(in) | J13.3, R_22.1, U6.7(1B) | ✅ |
| ENC_B_5V | Motor(out) / MCU(in) | J1.3, R_23.1, U6.6(2B) | ✅ |
| PWM_A | MCU(out) / Motor(in) | U1.IO10, U7.1(EN_IN1) | ✅ |
| DIR_A | MCU(out) / Motor(in) | U1.IO11, U7.2(PH_IN2) | ✅ |
| PWM_B | MCU(out) / Motor(in) | U1.IO12, U8.1(EN_IN1) | ✅ |
| DIR_B | MCU(out) / Motor(in) | U1.IO13, U8.2(PH_IN2) | ✅ |
| FAULT_A | Motor(out) / MCU(in) | U1.IO14, U7.4(FAULT_N), R_20.2 | ✅ |
| FAULT_B | Motor(out) / MCU(in) | U1.IO15, U8.4(FAULT_N), R_21.2 | ✅ |
| nSLEEP_A | MCU(out) / Motor(in) | U1.IO16, U7.3(SLEEP_N) | ✅ |
| nSLEEP_B | MCU(out) / Motor(in) | U1.IO17, U8.3(SLEEP_N) | ✅ |
| PWM_BLOWER | MCU(out) / Motor(in) | U1.IO18, J12.2 | ✅ |
| IR_RX | Motor(out) / MCU(in) | U1.IO21, U9.1(OUT) | ✅ |
| LED_RED | MCU(out) / Motor(in) | U1.IO38, R_30.1 | ✅ |
| LED_ORG | MCU(out) / Motor(in) | U1.IO39, R_31.1 | ✅ |
| LED_GRN | MCU(out) / Motor(in) | U1.IO40, R_32.1 | ✅ |
| LED_BLU | MCU(out) / Motor(in) | U1.IO41, R_33.1 | ✅ |
| BUZZER | MCU(out) / Motor(in) | U1.IO42, R_36.1 | ✅ |
| IR_SENS_1 | Motor(out) / MCU(in) | U1.IO1, OPT1.1(C), R_27.1, J15.3 | ✅ |
| IR_SENS_2 | Motor(out) / MCU(in) | U1.IO2, OPT2.1(C), R_28.1, J16.3 | ✅ |
| IR_SENS_3 | Motor(out) / MCU(in) | U1.IO3, OPT3.1(C), R_29.1, J17.3 | ✅ |
| CHG_STATUS | Battery(out) / Motor(in) | U5.4(CHRG), R_34.2 | ✅ |
| DONE_STATUS | Battery(out) / Motor(in) | U5.5(DONE), R_35.2 | ✅ |

44 label instances total = 22 × 2. Every GPIO assignment matches the Session_Starter GPIO map.

**TIER 1 — PASS**

---

## TIER 6 — Functional Block Completeness

Component counts from netlist `sheetpath` fields:

| Sheet | Expected | Actual | Status |
|---|---|---|---|
| 1 — PWR_Rails | 23 | 23 | ✅ |
| 2 — MCU_Peripherals | 14 | 14 | ✅ |
| 3 — Battery_Charger | 17 | 17 | ✅ |
| 4 — Motor_Sensing | 49 | 49 | ✅ |
| **Total** | **103** | **103** | ✅ |

**TIER 6 — PASS**

---

## Findings Table

| Tier | Sheet | Ref | Issue | Fix |
|---|---|---|---|---|
| — | — | — | None | — |

**Zero CRITICAL findings. Zero HIGH findings.**

---

## Session 1 Verdict

| Tier | Result |
|---|---|
| Tier 0 — ERC Baseline | **PASS** |
| Tier 1 — Cross-Sheet Label Integrity | **PASS** |
| Tier 6 — Functional Block Completeness | **PASS** |

**SESSION 1: PASS — proceed to Session 2.**

---

*Observation (not a finding, no action required): netlist nets `CPL_CPH_NODE_U10` and `CPL_CPH_NODE_U11` carry stale `U10`/`U11` suffixes while the DRV8874 charge-pump owners are `U7`/`U8`. Cosmetic net-name label only; electrically correct, no ERC impact. Optional cleanup at any time.*

*Deliverable: WCR_Phase4_Audit_Session1_Structure.md*
