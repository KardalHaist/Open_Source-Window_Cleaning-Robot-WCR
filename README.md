# WCR — Open-Source Window Cleaning Robot

> **Status: 🗄️ ARCHIVED.** I built this robot all the way to an assembled custom PCB and printed chassis. The finished robot could not hold suction on a window, so I've archived it. See [10 — Why Archived](10_Why_Archived/README.md).

<p align="center">
  <img src="07_Stencil_and_Reflow_Assembly/media/IMG_5201.jpg" width="32%" alt="Assembled WCR main board">
  <img src="05_PCB_Layout_KiCad_Pcbnew/renders/3D_render_iso.png" width="40%" alt="KiCad 3D render of the WCR main board">
  <img src="02_Reverse_Engineering_Chovery_CL-1/photos/02_initial_open/IMG_4871.jpg" width="24%" alt="Chovery CL-1 teardown">
</p>

## What this project is

A **window cleaning robot (WCR)** sticks to vertical glass with vacuum suction. Two rotating microfiber pads drive it and clean the glass at the same time. My goal was an **open-source, 3D-printable WCR** that any maker could build from:

1. **One custom PCB**, fabricated by JLCPCB
2. **3D-printed chassis parts** made on a consumer FDM printer
3. **Off-the-shelf motors, blower, sensors, and battery**

I'm an Electrical Engineering student, and I ran this as a full hardware development cycle:

**inspiration → MVP prototype → reverse engineering of a commercial unit → component selection → schematic → 4-layer PCB layout → fabrication → stencil and reflow assembly → mechanical integration**

Each step was gated, documented, and audited, mostly with Claude Code.

## Project at a glance

| | |
|---|---|
| **Reference unit (reverse engineered)** | Chovery CL-1 (model MW20230509): 24 V, 80 W, twin rotating pads, centrifugal vacuum |
| **MCU** | Espressif **ESP32-S3-WROOM-1-N8R2** (Wi-Fi/BLE, native USB) |
| **Motor drivers** | 2× TI **DRV8874PWPR** H-bridge (40 V, 2.5 A continuous, HTSSOP-16 thermal pad) |
| **Power** | 24 V input → TVS + P-FET reverse-polarity protection → TI **TPS54331** 5 V buck → **AMS1117-3.3** LDO |
| **Battery / UPS** | Consonance **CN3704** 4S Li-ion buck charger with an SS54 OR-ing diode for UPS backup |
| **Sensors / IO** | 3× TCRT5000L IR edge sensors, TSOP38238 IR remote receiver, Hall encoders through a 74LVC2T45 level shifter, 6 status LEDs, piezo buzzer |
| **Suction** | WS7040 24 V brushless centrifugal blower (6,500 Pa rated sealed) with an external driver, PWM-controlled |
| **Drive** | 2× JGY370 24 V 150:1 self-locking worm-gear motors with Hall encoders |
| **PCB** | **4-layer**, 70.5 × 85.0 mm, ENIG, 113 footprints, 96 nets, 122 vias. Stackup: Signal / GND / +24 V / Signal |
| **Tools** | Fusion 360, KiCad 9 (Eeschema + Pcbnew), JLCPCB, Cura, Claude Code |
| **Timeline** | January 2026 (MVP concept) → May 2026 (teardown and schematic) → July 2026 (fab order) → summer 2026 (assembly) → archived |

## Repository map: follow the build in order

Each folder has its own README with photos, technical detail, and the original files.

| # | Section | What's inside |
|---|---|---|
| 01 | [**Inspiration & Early Prototype**](01_Inspiration_and_Early_Prototype/README.md) | The single-fan rolling WCR concept that inspired me, my MVP propeller-duct prints, the first 12 V Arduino Nano + TB6612 schematics, and bench motor tests |
| 02 | [**Reverse Engineering: Chovery CL-1**](02_Reverse_Engineering_Chovery_CL-1/README.md) | Full teardown with caliper measurements of the chassis, vacuum impeller/volute, worm drivetrain, PCB, battery, and LED/remote behavior |
| 03 | [**Component Selection & BOM**](03_Component_Selection_and_BOM/README.md) | Why each major IC, motor, and blower was chosen, BOM corrections, datasheets, TI WEBENCH buck design |
| 04 | [**Schematic: KiCad Eeschema**](04_Schematic_KiCad_Eeschema/README.md) | 4-sheet hierarchical schematic (power, MCU, charger, motors/sensing), rendered sheet by sheet, plus the GPIO map, net index, and ERC reports |
| 05 | [**PCB Layout & Routing: KiCad Pcbnew**](05_PCB_Layout_KiCad_Pcbnew/README.md) | 4-layer stackup, net classes, placement zoning, per-layer copper plots, 3D renders, DRC, IR sensor breakout boards, full KiCad project |
| 06 | [**Fabrication: JLCPCB**](06_Fabrication_JLCPCB/README.md) | Gerbers, BOM/CPL, interactive BOM, order specification (stackup, ENIG, plugged vias), stencil spec |
| 07 | [**Stencil & Reflow Assembly**](07_Stencil_and_Reflow_Assembly/README.md) | Solder paste through a framed stencil (spread with a rubber kitchen spatula), hot-air reflow, microscope inspection |
| 08 | [**Mechanical: Fusion 360 & 3D Prints**](08_Mechanical_Fusion360_and_3D_Prints/README.md) | Vacuum chamber, rotating pad chamber, lid STLs, and the printed parts |
| 09 | [**AI Workflow: Claude Code & Audits**](09_AI_Workflow_Claude_Code_and_Audits/README.md) | Phase-gated "scope lock" system, anti-overreach rules, tiered schematic audits, and the real bugs those audits caught |
| 10 | [**Why Archived**](10_Why_Archived/README.md) | Weight and FDM porosity vs. suction physics: why the robot wouldn't stick, and what I'd do differently |

## System architecture

```
                 24 V / ≥100 W adapter                 4S Li-ion (14.8 V) UPS pack
                        │                                     │
              ┌─────────▼─────────┐                 ┌─────────▼─────────┐
              │ Polyfuse → AO4407A│                 │ CN3704 4S charger │
              │ P-FET (rev. pol.) │──── +24 V ─────►│ AO3407A + 22 µH   │
              │ → SMBJ24A TVS     │◄── SS54 OR-ing ─│ 100 mΩ sense      │
              └─────────┬─────────┘                 └───────────────────┘
                        │ +24 V (In2.Cu plane)
     ┌──────────────────┼──────────────────────┬──────────────────────┐
     ▼                  ▼                      ▼                      ▼
TPS54331 buck     DRV8874 #A             DRV8874 #B           WS7040 blower driver
 24 V → 5 V        → JGY370 motor A        → JGY370 motor B      (off-board, 24 V direct)
     │
     ├── 5 V: Hall encoders, TCRT5000L IR LEDs, buzzer, (spray pump)
     ▼
AMS1117-3.3 → ESP32-S3-WROOM-1 ── PWM/DIR/nSLEEP/FAULT ──► DRV8874 ×2
                     │ ── PWM ──────────────────────────► blower driver
                     │ ◄── 74LVC2T45 (5 V→3.3 V) ◄─────── Hall encoders A/B
                     │ ◄── ADC ◄──────────────────────── 3× TCRT5000L edge sensors
                     │ ◄── TSOP38238 (38 kHz NEC IR remote)
                     │ ◄── ADC: 24 V adapter-present divider (UPS detection)
                     └──► 6 status LEDs, piezo buzzer, USB-C (native USB)
```

## Highlights

- **Reverse engineering a commercial product end to end.** I took caliper measurements of every subsystem, identified the backward-curved aluminum impeller, the 24 V worm-gear drive with Hall feedback, and the UPS-only battery architecture, and turned all of it into design requirements.
- **A real mixed-signal power board.** It has a 24 V protected input, a switching buck with Type-II compensation, a 4S buck charger with Kelvin current sensing, two motor H-bridges with exposed thermal pads, and an ESP32 with an antenna keepout on all 4 copper layers.
- **First 4-layer board, routed by me.** I had zero Pcbnew experience before this. The board uses a solid GND reference plane on L2, a +24 V power plane on L3, noisy/quiet placement zoning, and stitched pours. It finished DRC with **0 unconnected pads**.
- **Hand-assembled with a stencil.** I used a JLCPCB framed stencil, solder paste spread with a rubber kitchen spatula, hot-air reflow, and USB-microscope inspection, including 0.5 mm-pitch VSSOP and HTSSOP thermal-pad parts.
- **Audits caught board-killing bugs before fab.** The structured AI audits found a TPS54331 EN pin tied straight to 24 V (6 V abs max), an open-loop buck feedback net, an N-FET where the charger needed a P-FET, a 10 mΩ sense resistor that would have commanded a 20 A charge, and DRV8874 VREF strapped to GND (current limit = 0 A). See [section 09](09_AI_Workflow_Claude_Code_and_Audits/README.md).

## What's not here

- **Firmware.** The project was archived before the planned firmware phase (Phase 7). No firmware or bench bring-up records exist.
- **The Fusion 360 source file (.f3d).** Only the exported STLs are in the project files.
- **A 427 MB early-stage video (`IMG_4828.MOV`).** It's too large for GitHub's 100 MB file limit, so it stays in my local archive.
- **KiCad auto-backup zips, `fp-info-cache`, a SnapEDA installer, and vendor library exports for other EDA tools** (Altium, Eagle, OrCAD, …). I left these out as clutter. Only the KiCad libraries the project uses are kept.

## License

My original work in this repo (documentation, KiCad design files, renders, STLs, photos) is released under the [MIT License](LICENSE). Third-party material is **not** covered: the manufacturer datasheets, vendor-supplied KiCad symbols/footprints/3D models in `WCR_CUSTOM_LIBS/`, the inspiration concept guide, and the Chovery product/manual. Those remain the property of their owners.

## Credits

- The single-fan rolling WCR concept in section 01 is **not my design**. It came from a project guide that inspired me, and it's credited there.
- The Chovery CL-1 is a commercial product by Chovery Technology Inc. I bought it, took it apart, and documented it for educational reverse engineering.
- Datasheets in `03_Component_Selection_and_BOM/datasheets/` belong to their respective manufacturers.
