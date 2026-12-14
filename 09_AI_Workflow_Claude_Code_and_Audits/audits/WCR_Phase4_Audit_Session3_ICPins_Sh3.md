# WCR Phase 4 — Audit Session 3: IC Pin Audit, Sheet 3 (Battery_Charger)

**Tier:** 2C
**Sheet:** 3 — `Battery_Charger.kicad_sch`
**Source of truth:** `WCR_V1_NETLIST.net` (Eeschema 9.0.6 export, 2026-05-26T13:42:47-0400)
**ICs audited:** U5 (CN3704 TSSOP-16), Q_CHG (AO3407A SOT-23), D_ORING (SS54 SMA)
**Datasheets referenced:** CN3704 Rev 1.2 (Consonance); AO3407A Rev 5 (Alpha & Omega)
**Audit date:** 2026-05-26

---

## U5 — CN3704 TSSOP-16 — Pin Verification Matrix

| Pin | Name | Required (Tier 2C spec) | Netlist net | Net code | Match |
|---|---|---|---|---|---|
| 1 | VG | VG_NODE → C_VG1 Pin 1 | /Battery_Charger/VG_NODE | 9 | ✅ |
| — | — | C_VG1 Pin 2 → +24V (NOT GND) | +24V | 3 | ✅ |
| 2 | PGND | GND | GND | 52 | ✅ |
| 3 | GND | GND | GND | 52 | ✅ |
| 4 | CHRG | CHG_STATUS (open-drain out) | /CHG_STATUS | 10 | ✅ |
| 5 | DONE | DONE_STATUS (open-drain out) | /DONE_STATUS | 13 | ✅ |
| 6 | TEMP | NTC_NODE (R_NTC_BIAS1 P2 + J7 P3) | /Battery_Charger/NTC_NODE | 7 | ✅ |
| 7 | EOC | EOC_NODE → R_EOC1 P1; R_EOC1 P2 → GND | Net-(U5-EOC) | 75 | ✅ |
| 8 | COM1 | C_COM1 P1; C_COM1 P2 → GND | Net-(U5-COM1) | 71 | ✅ |
| 9 | COM2 | R_COM2 P1; R_COM2 P2 → C_COM2 P2; C_COM2 P1 → GND (series RC) | Net-(U5-COM2) → Net-(C_COM2-Pad2) | 72, 53 | ✅ |
| 10 | TEST | GND direct wire (NOT NC flag) | GND | 52 | ✅ |
| 11 | COM3 | C_COM3 P2; C_COM3 P1 → GND | Net-(U5-COM3) | 73 | ✅ |
| 12 | NC | NC flag, unwired | unconnected-(U5-NC-Pad12), pintype no_connect | 93 | ✅ |
| 13 | CSP | CSP_NODE (L_CHG1 P2 / R_SNS1 P1) | /Battery_Charger/CSP_NODE | 6 | ✅ |
| 14 | BAT | BAT_OUT_NODE (R_SNS1 P2 / battery+) | /Battery_Charger/BAT_OUT_NODE | 5 | ✅ |
| 15 | VCC | +24V (single connection) | +24V | 3 | ✅ |
| 16 | DRV | Q_CHG1 Gate (Pin 1) | Net-(U5-DRV) | 74 | ✅ |

All 16 physical pins enumerated exactly once in netlist. No floating, no double-driven, no mis-rail.

**U5 — CN3704: PASS**

---

## Q_CHG — AO3407A SOT-23 (P-channel) — Pin Verification

| Pin | Name | Required | Netlist | Match |
|---|---|---|---|---|
| 1 | Gate | CN3704 DRV (U5 Pin 16) | Net-(U5-DRV), code 74 | ✅ |
| 2 | Source | +24V (P-ch: source = high rail) | +24V, code 3 | ✅ |
| 3 | Drain | SW_NODE | /Battery_Charger/SW_NODE, code 8 | ✅ |

Channel type: component value field = `AO3407A`; library `AO3407A`; footprint `SOT95P280X125-3N`; description field = "P-Channel 30 V 4.3A". **P-channel confirmed** — not N-channel. DRV→Gate, Source→+24V topology is valid for a P-channel high-side buck switch.

**Q_CHG — AO3407A: PASS**

---

## D_ORING — SS54 SMA — Pin Verification

| Pin | Func | Required | Netlist | Match |
|---|---|---|---|---|
| 1 | K (cathode) | +24V | +24V, code 3 | ✅ |
| 2 | A (anode) | BAT_OUT_NODE | /Battery_Charger/BAT_OUT_NODE, code 5 | ✅ |

Orientation correct: anode on battery side, cathode on +24V rail. Diode is reverse-biased in normal operation (V_BAT < +24V). No battery-to-rail short path. Value = SS54 (5A) — matches Sheet 3 spec.

**D_ORING — SS54: PASS**

---

## Findings Table

| Tier | Sheet | Ref | Pin | Issue | Fix |
|---|---|---|---|---|---|
| 2C | 3 | — | — | None | — |

**No CRITICAL findings. No HIGH findings.**

---

## Per-IC Verdict

| IC | Verdict |
|---|---|
| U5 — CN3704 TSSOP-16 | **PASS** |
| Q_CHG — AO3407A SOT-23 | **PASS** |
| D_ORING — SS54 SMA | **PASS** |

## Session Verdict

**TIER 2C — Sheet 3 IC Pin Audit: PASS**

All 16 CN3704 pins, all 3 AO3407A pins, and the SS54 OR-ing diode verify clean against the netlist. The netlist export (2026-05-26) already incorporates every Sheet 3 correction C1–C9; no regression and no new defect detected.

---

*Deliverable: WCR_Phase4_Audit_Session3_ICPins_Sh3.md*
*Tier 2C — per WCR_Phase4_PrePCB_Audit_Plan.md, Session 3*
*Audit date: 2026-05-26*
