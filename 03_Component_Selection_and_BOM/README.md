# 03 — Component Selection & BOM

[← 02 Reverse Engineering](../02_Reverse_Engineering_Chovery_CL-1/README.md) · [Main README](../README.md) · Next: [04 — Schematic →](../04_Schematic_KiCad_Eeschema/README.md)

**Dates:** May 16 to 20, 2026 · **Source docs:** [`WCR_Phase2_MajorComponents.md`](WCR_Phase2_MajorComponents.md), [`WCR_Phase3_BOM_Group5_Update.md`](WCR_Phase3_BOM_Group5_Update.md)

Phase 2 picked the ~12 major parts. Phase 3 filled in every passive. The rule for both phases was: **match the reference unit's complexity (~40 parts ±20 %) and only deviate for a concrete reason**, such as a voltage rating that's too low, an obsolete part, or a specific user requirement.

## Main PCB components (as-built designators)

| Ref | Part | Role | Why this part |
|---|---|---|---|
| **U5** | **ESP32-S3-WROOM-1-N8R2** | MCU | Dual-core 240 MHz LX7, Wi-Fi + BLE 5, **native USB-OTG** (no CH340 needed), LEDC/MCPWM PWM, 12-bit ADC. The non-U variant has an onboard PCB antenna. N8R2 = 8 MB flash + 2 MB PSRAM |
| **U6, U8** | **TI DRV8874PWPR** ×2 | H-bridge per drive motor | **VM 4.5–40 V**, 2.5 A continuous / 5 A peak, 310 mΩ HS+LS, PH/EN (PWM + DIR) control, nFAULT, OCP/OTP/UVLO, IPROPI current sense. Replaced the TB6612FNG, which is only rated to 15 V |
| **U1** | **TI TPS54331DDA** | 24 V → 5 V buck, 3 A | 3.5–28 V in, 570 kHz, 0.8 V reference, HSOP-8 PowerPAD (DDA). **Non-synchronous**, so it needs an external SS34 catch diode |
| **U2** | **AMS1117-3.3** | 5 V → 3.3 V LDO | Simple and proven. Dissipation is (5 − 3.3) × 0.5 A ≈ 0.85 W, so it sits on a copper pour |
| **U3** | **Consonance CN3704** | 4S Li-ion buck charger | Fixed 16.8 V CV, set entirely by hardware (no I²C), NTC input, CHRG/DONE open-drain status. **Replaced the TI BQ25713** (I²C buck-boost NVDC), which was far more than a UPS-only clone needed |
| **U4** | **SN74LVC2T45DCUR** | 2-ch level shifter | Translates 5 V Hall-encoder signals down to 3.3 V ESP32 inputs (VSSOP-8, 0.5 mm pitch) |
| **U7** | **Vishay TSOP38238** | IR remote receiver | 38 kHz carrier, NEC protocol, active-low output |
| **Q1** | **AO4407A** | Reverse-polarity P-FET | −30 V, SO-8, gate divider sets Vgs ≈ −12 V |
| **Q_CHG1** | **AO3407A** | CN3704 high-side switch | **Must be P-channel**: −30 V / −4.3 A, 48 mΩ max |
| **Q2, Q_SPRAY1** | **AO3400A** | Low-side switches | Piezo buzzer drive; optional water-spray pump (added late) |
| **D1** | **SMBJ24A** | TVS on the 24 V input | Clamps ≤ 29.6 V, under the CN3704's 30 V abs max |
| **D_ORING1** | **SS54** (5 A) | UPS OR-ing diode | Battery → +24 V rail when the adapter is absent. The battery-only load is ~4.2 A, so SS34 (3 A) wasn't enough |
| **L1 / L_CHG1** | 6.8 µH (YNR6045) / 22 µH (SL1040) | Buck / charger inductors | |

## Off-board components

| Part | Spec | Notes |
|---|---|---|
| **Drive motors** | 2× **JGY370 24 V 150:1** worm gear with Hall encoder | 40 RPM no-load, **6.7 kg·cm stall** (5.16 kg·cm required, 30 % margin), 0.6 A stall. Self-locking, so no backdrive on power loss |
| **Blower** | **WS7040-24V** brushless centrifugal + external driver | **6,500 Pa sealed** (9.3× the 700 Pa adhesion target), 280 L/min open, 2.8 A, 70 × 70 × 37.5 mm. The PCB only sends one PWM wire; 24 V goes straight to the driver board |
| **Battery** | 4S 1800 mAh LiPo, 45C, XT60 | 64 × 36 × 35 mm, **186 g** |
| **BMS** | 4S 25 A protection board | External, about $2.75 |
| **Edge sensors** | 3× TCRT5000L on small breakout PCBs | See [section 05](../05_PCB_Layout_KiCad_Pcbnew/README.md#ir-sensor-breakout-boards) |

### Scope changes in Phase 2, with reasons

| Original plan | Final | Reason |
|---|---|---|
| DF-5015 3D-printer blower | **WS7040 BLDC** | 5015 fans only reach ~190–300 Pa, which fails the 700 Pa adhesion requirement |
| JGB37-520 motor | **JGY370 150:1 worm + Hall** | Better torque margin, self-locking, encoder built in |
| Blower MOSFET on PCB | Cut | The WS7040 driver handles power switching; the ESP32 only sends PWM |
| Standalone AH3144E Hall sensors | Cut | Hall encoders are built into the JGY370 |
| BQ25713 (I²C) | **CN3704** (2026-05-19) | Over-spec'd. Removing it also freed the I²C pins (GPIO8 became the adapter-sense ADC; GPIO9 was later used for the spray pump) |

## Key calculations

**Buck output (TPS54331):**
```
Vout = Vref · (1 + R_FB1/R_FB2) = 0.8 V · (1 + 105 kΩ / 20 kΩ) = 5.00 V
```

**Charger current (CN3704), and the bugs the audit caught:**
```
I_CH = 200 mV / R_SNS
  R_SNS = 10 mΩ  → 20 A   ✗ (would destroy the pack)
  R_SNS = 100 mΩ → 2 A    ✓  P = I²R = 0.4 W → 1206 / 0.5 W part
End-of-charge: R_EOC 47 kΩ → terminates at 39 % of I_CH (pack never full) ✗
               R_EOC 1 kΩ  → 9.81 % ≈ 196 mA ≈ C/10 for 1800 mAh ✓
```

**DRV8874 thermal at stall:**
```
P = I² · R_DS(on) = (1.4 A)² · 0.31 Ω ≈ 0.61 W → exposed pad + ≥4 thermal vias to GND plane
```

**Adapter-present sense (GPIO8, ADC1_CH7):**
```
100 kΩ / 10 kΩ divider: 24 V → 2.18 V (adapter) ; ~14.8 V → 1.30 V (battery only)
Threshold < 1.636 V for > 50 ms ⇒ running on UPS → descend
```

## TI WEBENCH buck design

I used TI WEBENCH to check the TPS54331 loop compensation. The final board uses the WEBENCH **Rcomp = 66.5 kΩ, Ccomp = 1 nF, Ccomp2 = 10 pF (C0G)**. The feedback divider was scaled to 105 k/20 k, and the inductor became 6.8 µH.

![TPS54331 WEBENCH schematic](webench/TPS_WEBENCH.png)

## Datasheets

The full datasheets are in [`datasheets/`](datasheets/). The **"important pages"** extracts in [`datasheets/important_pages/`](datasheets/important_pages/) are the pages I pulled out to feed into each AI audit session (pinouts, typical application circuits, abs-max tables). That way every audit finding cites a specific datasheet page.

| Part | Datasheet |
|---|---|
| ESP32-S3-WROOM-1 | [full](datasheets/ESP32-S3-WROOM-1.pdf) · [key pages](datasheets/important_pages/ESP32-S3-WROOM-1_Important_Pages.pdf) |
| DRV8874 | [full](datasheets/DRV8874_H-Bridge_Motor_Driver_With_Integrated_Current_Sense_and_Regulatio.pdf) · [key pages](datasheets/important_pages/DRV8874_H-Bridge_Motor_Driver__Important_Pages.pdf) |
| TPS54331 | [full](datasheets/tps54331DR.pdf) · [key pages](datasheets/important_pages/tps54331DR_Important_Pages.pdf) |
| CN3704 | [full](datasheets/CONSONANCECN3704.pdf) · [key pages](datasheets/important_pages/CONSONANCECN3704_Important_Pages.pdf) |
| AMS1117-3.3 | [full](datasheets/AMS1117-3.3.pdf) |
| 74LVC2T45 | [full](datasheets/74LVC_LVCH2T45.pdf) |
| AO3400A / AO3407A / AO4407A | [3400A](datasheets/AO3400A.PDF) · [3407A](datasheets/AO3407A_datasheet.pdf) · [4407A](datasheets/AO4407A.pdf) |
| TSOP38238 / TSOP38230 | [38238](datasheets/TSOP38238_Vishay.pdf) · [38230](datasheets/TSOP38230.PDF) |
| TCRT5000(L) | [TCRT5000](datasheets/TCRT5000.PDF) · [TCRT5000L](datasheets/tcrt5000L_DATASHEEET.pdf) |

The full as-ordered BOM with LCSC part numbers is in [section 06](../06_Fabrication_JLCPCB/README.md).
