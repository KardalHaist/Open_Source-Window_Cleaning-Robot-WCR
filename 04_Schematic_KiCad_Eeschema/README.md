# 04 — Schematic Capture: KiCad Eeschema

[← 03 Component Selection](../03_Component_Selection_and_BOM/README.md) · [Main README](../README.md) · Next: [05 — PCB Layout →](../05_PCB_Layout_KiCad_Pcbnew/README.md)

**Dates:** May 17 to July 5, 2026 · **Tool:** KiCad 8 → 9.0.6 (re-exported here with KiCad 10) · **Project files:** [`../05_PCB_Layout_KiCad_Pcbnew/kicad_project/`](../05_PCB_Layout_KiCad_Pcbnew/kicad_project/)

The schematic is a **hierarchical design**: a root sheet holding four functional sub-sheets connected by hierarchical labels. Each sheet was captured in its own session from a pin-by-pin netlist spec (see [`phase4_sheet_docs/`](phase4_sheet_docs/)), then checked by ERC and a tiered AI audit before layout.

> 🔍 Click any image to open it full size. The **SVGs** in [`exports/`](exports/) are vector and zoom without loss. A single multi-page **[PDF of all sheets](exports/WCR_V1_Schematic_All_Sheets.pdf)** is also included.

| Sheet | File | Functional block |
|---|---|---|
| Root | `KICAD_WCR_FINAL_FILES_PCB_CREATION.kicad_sch` | Navigation: 4 sheet symbols + PWR_FLAGs |
| 1 | `PWR_Rails.kicad_sch` | 24 V input protection, TPS54331 5 V buck, AMS1117 3.3 V LDO |
| 2 | `MCU_Peripherals.kicad_sch` (titled *MCU_Core*) | ESP32-S3, USB-C, EN/BOOT, strapping, adapter-sense ADC, 74LVC2T45 |
| 3 | `Battery_Charger.kicad_sch` | CN3704 4S charger, P-FET buck stage, compensation, NTC, OR-ing diode |
| 4 | `Motor_Sensing.kicad_sch` | DRV8874 ×2, encoders, IR edge sensors, TSOP38238, LEDs, buzzer, blower PWM, spray pump |

---

## Root sheet

[![Root sheet](exports/0_Root_Sheet.png)](exports/0_Root_Sheet.svg)

## Sheet 1 — Power rails

[![Sheet 1 PWR_Rails](exports/1_PWR_Rails.png)](exports/1_PWR_Rails.svg)

**24 V input chain:** `J1 barrel jack → F1 polyfuse → Q1 AO4407A P-FET (reverse polarity) → D1 SMBJ24A TVS → C_BULK 100 µF + 100 nF → +24V`
- The P-FET source faces the load and its body diode conducts first, so the FET only turns on with correct polarity. A 10 k/10 k gate divider holds **Vgs ≈ −12 V**, inside the ±20 V rating.
- The TVS clamps ≤ 29.6 V, which protects the CN3704 (30 V abs max) and the TPS54331 (28 V operating).

**TPS54331 5 V buck:**
- **EN UVLO divider** (R_EN_HI 100 k / R_EN_LO 10 k). An earlier revision tied EN straight to 24 V (abs max 6 V). The audit caught it.
- BOOT 100 nF, SS 10 nF soft-start, **Type-II compensation** (R_COMP 66.5 k in *series* with C_COMP 1 nF, plus 10 pF C0G high-frequency pole)
- Feedback 105 k / 20 k → 5.00 V. 6.8 µH inductor, 2× 47 µF output.
- **SS34 catch diode on PH.** Without it, the switch node of this non-synchronous part rings negative (≈ −18.8 V was estimated) and destroys U1.

**AMS1117-3.3:** 10 µF in, 22 µF tantalum out (the AMS1117 needs output ESR to stay stable).

## Sheet 2 — MCU core

[![Sheet 2 MCU core](exports/2_MCU_Core.png)](exports/2_MCU_Core.svg)

- **ESP32-S3-WROOM-1-N8R2.** EN RC reset (10 k + 1 µF) with an SW2 RESET button; GPIO0 10 k pull-up with an SW1 BOOT button; strapping pulls per the Espressif datasheet.
- **USB-C (16-pin, USB 2.0)** goes directly to the native USB pins (GPIO19 D−, GPIO20 D+). 5.1 kΩ pull-downs on CC1 and CC2 make it a sink/UFP.
- **74LVC2T45** with VCCA = 3.3 V (ESP32 side), VCCB = 5 V (encoder side), DIR tied to fix the B→A direction, 100 nF on each supply.
- **V_ADAPTER_SENSE:** 100 k / 10 k divider from +24 V into GPIO8 (ADC1_CH7, 11 dB attenuation). It detects when the adapter is lost so the robot knows it's on the UPS battery.

### GPIO map (ESP32-S3)

| GPIO | Net | Dir | Function | | GPIO | Net | Dir | Function |
|---|---|---|---|---|---|---|---|---|
| 0 | BOOT strap | in | Boot button | | 14 | FAULT_A | in | DRV8874 A nFAULT |
| 1 | IR_SENS_1 | in (ADC) | Edge sensor 1 | | 15 | FAULT_B | in | DRV8874 B nFAULT |
| 2 | IR_SENS_2 | in (ADC) | Edge sensor 2 | | 16 | nSLEEP_A | out | Driver A sleep |
| 3 | IR_SENS_3 | in (ADC) | Edge sensor 3 | | 17 | nSLEEP_B | out | Driver B sleep |
| 4 | ENC_A (3.3 V) | in | Encoder A via U4 | | 18 | PWM_BLOWER | out | WS7040 speed |
| 5 | ENC_B (3.3 V) | in | Encoder B via U4 | | 19 / 20 | USB_DN / USB_DP | io | Native USB |
| 8 | V_ADAPTER_SENSE | in (ADC1_CH7) | 24 V present | | 21 | IR_RX | in | TSOP38238 |
| 9 | SPRAY_GATE | out | Spray pump FET (late add) | | 38–41 | LED_RED/ORG/GRN/BLU | out | Status LEDs |
| 10 | PWM_A | out | DRV8874 A EN/IN1 | | 42 | BUZZER | out | Piezo via Q2 |
| 11 | DIR_A | out | DRV8874 A PH/IN2 | | 35–37 | — | — | **Unavailable**: bonded to PSRAM on the N8R2 |
| 12 | PWM_B | out | DRV8874 B EN/IN1 | | | | | |
| 13 | DIR_B | out | DRV8874 B PH/IN2 | | | | | |

## Sheet 3 — Battery charger (CN3704)

[![Sheet 3 Battery charger](exports/3_Battery_Charger.png)](exports/3_Battery_Charger.svg)

A **P-channel high-side buck charger** for a 4S pack (16.8 V CV):

| CN3704 pin | Net | Notes |
|---|---|---|
| 1 VG | C_VG 100 nF → VCC | Internal gate-driver regulator bypass. **Goes to +24 V, not GND** |
| 4 CHRG / 5 DONE | CHG_STATUS / DONE_STATUS | Open-drain. Drives red/green LEDs on sheet 4 (+3.3 V → LED → 180 Ω → pin, ≈ 7.2 mA) |
| 6 TEMP | NTC_NODE | Pack NTC on J7 pin 3, with a 10 k bias so TEMP doesn't float if the NTC wire is open |
| 7 EOC | R_EOC 1 k → GND | Terminates at ≈ C/10 |
| 8/9/11 COM1-3 | 470 pF ; 120 Ω + 220 nF series ; 100 nF | Loop compensation, required by the datasheet |
| 13 CSP / 14 BAT | across **R_SNS 100 mΩ** | Kelvin-routed sense resistor → 2 A charge |
| 15 VCC | +24 V (with a 20 k bleed resistor) | Bleed prevents erratic sleep wake-ups from P-FET leakage |
| 16 DRV | Q_CHG1 (AO3407A) gate | Source on +24 V, drain to the switch node → 22 µH → CSP |

**UPS OR-ing:** SS54 with **anode on BAT+ and cathode on +24 V**. It's reverse-biased while the adapter is present. When the adapter is lost, the battery feeds the 24 V rail through it.

## Sheet 4 — Motors & sensing

[![Sheet 4 Motor sensing](exports/4_Motor_Sensing.png)](exports/4_Motor_Sensing.svg)

- **DRV8874 ×2** in PH/EN mode. VM gets 10 µF + 100 nF, plus 22 nF between CPH and CPL (charge pump). PMODE and IMODE are strapped for fixed-off-time current chopping. **VREF = +3.3 V.** An earlier revision put VREF on GND, which makes I_TRIP = 0 A so neither motor could ever drive (DRV8874 §7.3.3.2). nFAULT has a 10 k pull-up to 3.3 V.
- **Encoders:** 3-pin JST (5 V, GND, signal) with a 10 k pull-up, routed to the 74LVC2T45 on sheet 2.
- **IR edge sensors:** 3× TCRT5000L on off-board breakouts. The phototransistor collector has a **10 k pull-up to +3.3 V (not 5 V)** so the ESP32 ADC never sees 5 V. The IR LED is fed from 5 V through 1 k.
- **TSOP38238:** 100 Ω supply RC with 100 nF + 10 µF, to filter BLE-burst ripple on the 3.3 V rail.
- **Buzzer:** TMB12A05 driven low-side by AO3400A (1 k gate resistor, 10 k pull-down). At 3.3 V gate drive there's ~1.85 V of overdrive above Vgs(th) max.
- **Blower:** a 2-pin JST carries PWM_BLOWER + GND to the external WS7040 driver.
- **Spray pump (late addition):** AO3400A low-side switch from GPIO9, 220 Ω gate resistor, 10 k pull-down, and an SS34 flyback diode with **cathode on +5 V**. The first draft had this diode reversed, which would have shorted +5 V through the FET.
- **Status LEDs:** red/orange/green/blue on GPIO38–41, plus the CHG/DONE LEDs from the charger, all with 180 Ω resistors.

## Cross-sheet signal index (22 hierarchical labels)

Every hierarchical label appears on exactly two sheets: `ENC_A_5V, ENC_B_5V, PWM_A/B, DIR_A/B, FAULT_A/B, nSLEEP_A/B, PWM_BLOWER, IR_RX, LED_RED/ORG/GRN/BLU, BUZZER, IR_SENS_1/2/3, CHG_STATUS, DONE_STATUS`. Global power nets are `+24V, +5V, +3.3V, GND`. `+24V_RAW` (before the fuse and FET) stays local to sheet 1.

## ERC

| Report | Result |
|---|---|
| [`ERC_1_PWR.rpt`](erc_reports/ERC_1_PWR.rpt) (May 17, first sheet) | 35 errors / 5 warnings: duplicate refs, undriven power pins, unannotated parts. Normal for a first pass |
| [`ERC_ALL_SHEETS_1.rpt`](erc_reports/ERC_ALL_SHEETS_1.rpt) (May 22, all sheets) | **0 errors** / 28 warnings |
| [`ERC_final_rerun_kicad10.rpt`](erc_reports/ERC_final_rerun_kicad10.rpt) (final, re-run for this repo) | **0 errors** / 32 warnings. All are `pin_to_pin` (Unspecified ↔ Passive pin types on imported vendor symbols), `lib_symbol_mismatch` (symbols edited locally after import), and one `multiple_net_names` |

## Files

| Path | Contents |
|---|---|
| [`exports/`](exports/) | Per-sheet SVG + PNG renders and an all-sheets PDF |
| [`phase4_sheet_docs/`](phase4_sheet_docs/) | Per-sheet capture specs: component lists, pin-to-pin netlists, corrections logs. Start with the [Session Starter](phase4_sheet_docs/WCR_Phase4_Session_Starter.md) (GPIO map, net naming rules, open actions) |
| [`erc_reports/`](erc_reports/) | ERC reports from first pass to final |
| [`snapshot_2026-06-06_root_plus_subsheets/`](snapshot_2026-06-06_root_plus_subsheets/) | The audited schematic set and `WCR_V1_NETLIST.net` as frozen for the Phase 5 hand-off. The netlist was the "source of truth" for every audit |

> **Designator note:** the project was re-annotated during layout, so the Phase 4 docs use earlier refs (e.g. TPS54331 = U3, ESP32 = U1, DRV8874 = U7/U8). The renders and [as-ordered BOM](../06_Fabrication_JLCPCB/production_files/BOM-KICAD_WCR_FINAL_FILES_PCB_CREATION.csv) use the final refs (TPS54331 = U1, ESP32 = U5, DRV8874 = U6/U8).
