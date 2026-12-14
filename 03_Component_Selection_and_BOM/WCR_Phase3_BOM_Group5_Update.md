# WCR Phase 3 Full BOM — Group 5 Update Patch
**Apply this to:** `WCR_Phase3_FullBOM.md` — replace Group 5 section and update Change Log + unique count summary.
**Reason:** Sheet 3 schematic session identified C1–C6 pre-flight corrections vs. Passover document.
**Date:** 2026-05-20

---

## Change Log Entry to ADD at top of WCR_Phase3_FullBOM.md Change Log

| Action | Component | Reason |
|---|---|---|
| **CORRECTED** | Q_CHG: AO3400A (N-ch SOT-23) → **AO3407A (P-ch SOT-23, −30V/−4.3A)** | CN3704 requires P-channel MOSFET switch. AO3400A (N-ch) never conducts in this topology — charger dead on arrival. Confirmed: CN3704 datasheet p.7 (Gate Drive), p.9 (MOSFET Selection), and AO3407A datasheet p.1/p.2 (Rev 5, AOS). |
| **CORRECTED** | R_SNS: 10mΩ → **100mΩ / 0.5W / 1206** | I_CH = 200mV/R_CS. 10mΩ → 20A (destroys battery). 100mΩ → 2A target. P_diss = 0.4W — 1206/0.5W provides 1.25× margin. |
| **CORRECTED** | R_EOC: 47kΩ → **1kΩ / 1% / 0603** | 47kΩ → I_EOC/I_CH = 39.2% → terminates charge at 784mA → battery never full. 1kΩ → 9.81% → 196mA ≈ C/10 for 1800mAh. Draws from existing 1kΩ pool (buzzer base R). **−1 unique value** (47kΩ removed). |
| **DELETED** | C_BOOT_CHG (100nF bootstrap cap) | CN3704 has no BOOT pin. P-channel buck topology requires no bootstrap capacitor. |
| **ADDED** | C_COM1: 470pF / 50V / X7R / 0603 | CN3704 COM1 pin compensation — datasheet p.7 item (1). **+1 unique value.** |
| **ADDED** | R_COM2: 120Ω / 1% / 0603 | CN3704 COM2 pin compensation series resistor — datasheet p.7 item (2). **+1 unique value.** |
| **ADDED** | C_COM2: 220nF / 50V / X7R / 0603 | CN3704 COM2 pin compensation series cap — datasheet p.7 item (2). **+1 unique value.** |
| **ADDED** | C_COM3: 100nF / 50V / X7R / 0603 | CN3704 COM3 pin compensation — datasheet p.7 item (3). From existing 100nF pool. +0 unique. |
| **ADDED** | C_VG: 100nF / 50V / X7R / 0603 | CN3704 Pin 1 (VG) = internal gate driver regulator output. Requires 100nF bypass cap between VG (Pin1) and VCC (Pin15) per pin description. Missing = noisy/failed gate drive at startup. From 100nF pool. +0 unique values. |
| **ADDED** | R_BLEED_CHG: 20kΩ / 1% / 0603 | In parallel with C_IN_CHG. Prevents P-FET body diode leakage from charging C_IN_CHG in sleep mode, causing erratic wakeups. CN3704 datasheet p.10 recommendation. From existing 20kΩ pool. +0 unique. |

**Net unique value delta:** −1 (47kΩ) +1 (AO3407A, if AO3400A stays for Q_BUZ) +1 (470pF) +1 (120Ω) +1 (220nF) = **+3 net** → total **45 unique values** (was 42 entering Sheet 3 session).

---

## REPLACEMENT: GROUP 5 — CN3704 Charger + UPS Passives (Block 4)

Replace the existing Group 5 table in WCR_Phase3_FullBOM.md with the following:

| Line | Ref | Description | Value / Spec | Package | Qty | LCSC Note |
|---|---|---|---|---|---|---|
| 33 | Q_CHG | P-Channel MOSFET — CN3704 buck switch | **AO3407A**, −30V / −4.3A / Vgs(th) max −2.4V / Rds(on) max 48mΩ @ Vgs=−10V / P_d 1.4W SOT-23 | SOT-23 | 1 | LCSC Extended — **⚠️ P-channel required. AO3400A (N-ch) is wrong.** |
| 34 | D_CHG_CAT | Schottky — CN3704 catch/freewheeling diode (D2) | SS34, 40V / 3A | SMA (DO-214AC) | 1 | LCSC Basic — same part as Sheet 1 D2 |
| 35 | D_ORING | Schottky — UPS OR-ing diode | **SS54**, 40V / **5A** | SMA (DO-214AC) | 1 | LCSC — **⚠️ Must be SS54 (5A). SS34 (3A) insufficient: battery-only load ~4.2A.** |
| 36 | L_CHG | Shielded charger inductor | 4.7 µH, Isat 4.4A, DCR ≤ 80mΩ — Bourns SRR1260-4R7Y | SMD 12.5×12.5mm | 1 | LCSC Extended |
| 37 | C_IN_CHG | CN3704 VCC input bypass cap | 10 µF / 50V / X5R | 0805 | 1 | ➕ Qty to C_IN_BUCK pool |
| 38 | R_BLEED_CHG | VCC sleep-mode bleed resistor | 20 kΩ / 1% | 0603 | 1 | ➕ Qty to R_FB2 pool (20kΩ) — prevents erratic sleep cycling per CN3704 p.10 |
| 39 | C_OUT_CHG | Battery output bypass cap | 10 µF / 50V / X5R | 0805 | 1 | ➕ Qty to C_IN_BUCK pool |
| 40 | C_COM1 | COM1 loop compensation cap | **470 pF / 50V / X7R** | 0603 | 1 | New unique value — CN3704 COM1 pin, datasheet p.7 item (1) |
| 41 | R_COM2 | COM2 loop compensation series R | **120 Ω / 1%** | 0603 | 1 | New unique value — CN3704 COM2 series R, datasheet p.7 item (2) |
| 42 | C_COM2 | COM2 loop compensation series C | **220 nF / 50V / X7R** | 0603 | 1 | New unique value — CN3704 COM2 series C, datasheet p.7 item (2); series with R_COM2, not parallel |
| 43 | C_COM3 | COM3 loop compensation cap | 100 nF / 50V / X7R | 0603 | 1 | ➕ Qty to C_BYPASS_24V pool (100nF) |
| 44 | R_SNS | Current sense resistor — Kelvin | **100 mΩ / 0.5W** | 1206 | 1 | LCSC Extended — **⚠️ 10mΩ (old) = 20A charge. 100mΩ → 2A. Kelvin routing required.** |
| 45 | R_EOC | End-of-charge current programming | **1 kΩ / 1%** | 0603 | 1 | ➕ Qty to R_BUZ pool (1kΩ) — **⚠️ 47kΩ (old) = 39.2% EOC → battery never full. 1kΩ → 9.81% = C/10.** |
| 46 | R_NTC_BIAS | NTC parallel bias resistor | 10 kΩ / 1% | 0603 | 1 | ➕ Qty to 10kΩ pool — in parallel with battery NTC; prevents TEMP float if NTC wire disconnects |
| 47 | J7 | Battery + NTC connector | 3-pin JST-XH (BAT+, BAT−, NTC) | Through-hole | 1 | ➕ Qty to 3-pin JST-XH pool |
| 48 | C_VG | VG pin bypass cap — CN3704 Pin 1 | **100 nF / 50V / X7R** | 0603 | 1 | ➕ Qty to 100nF pool (same as C_BYPASS_24V, C_BOOT, C_COM3). +0 unique values. Required between VG (Pin1) and VCC (Pin15) — stabilizes internal gate driver regulator. Missing = noisy/failed gate drive at startup. |

> Group 5 component count: **16 lines** (U5 CN3704 is in Group 1 Line 5)
>
> ⚠️ **Sheet 3 open action A15:** CN3704 TSSOP-16 physical pin numbers unconfirmed — datasheet pages 1–3 did not render in uploaded PDFs. Verify against EasyEDA C51659 symbol or fresh datasheet download before KiCad entry.

---

## Updated Unique Component Value Summary

Replace the existing summary in WCR_Phase3_FullBOM.md:

| Metric | Previous (entering Sheet 3) | After Sheet 3 corrections | Delta |
|---|---|---|---|
| Unique component values | 42 | **45** | +3 |
| New values added | — | 470pF (C_COM1), 120Ω (R_COM2), 220nF (C_COM2), AO3407A* | +4 |
| Values removed | — | 47kΩ (R_EOC), 10mΩ (R_SNS replaced same slot) | −1 |
| Within 32–48 guardrail | ✅ | ✅ | — |

*AO3407A counted as +1 only if AO3400A is fully removed from BOM at Sheet 4 (Action A14). If AO3400A is retained for Q_BUZ, net change is +3 (not +4).

---

## AO3407A Key Specifications (for BOM reference)

| Parameter | Value | Source |
|---|---|---|
| V_DS max | −30V | AO3407A datasheet p.1 |
| I_D continuous (25°C) | −4.3A | AO3407A datasheet p.1 |
| V_GS(th) | min −1.4V / typ −1.9V / max −2.4V | AO3407A datasheet p.2 |
| V_GS abs max | ±20V | AO3407A datasheet p.1 |
| R_DS(on) @ V_GS=−10V | typ 34mΩ / max 48mΩ | AO3407A datasheet p.2 |
| P_d (SOT-23, 25°C) | 1.4W | AO3407A datasheet p.1 |
| SOT-23 Pin 1 | Gate | AO3407A datasheet p.1 top-view |
| SOT-23 Pin 2 | Source | AO3407A datasheet p.1 top-view |
| SOT-23 Pin 3 | Drain | AO3407A datasheet p.1 top-view |

---

*Patch document: WCR_Phase3_BOM_Group5_Update.md*
*Apply to: WCR_Phase3_FullBOM.md Group 5 section*
*Date: 2026-05-20*
*All corrections derived from: CN3704 Rev 1.2 (Consonance Electronics) + AO3407A Rev 5 (Alpha & Omega Semiconductor)*
