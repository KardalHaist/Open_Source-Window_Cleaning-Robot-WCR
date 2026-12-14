# 05 — PCB Layout & Routing: KiCad Pcbnew

[← 04 Schematic](../04_Schematic_KiCad_Eeschema/README.md) · [Main README](../README.md) · Next: [06 — Fabrication →](../06_Fabrication_JLCPCB/README.md)

**Dates:** June 6 (pre-layout planning) to July 5, 2026 (Gerbers), final save August 22 · **Tool:** KiCad 9.0.6 · **My Pcbnew experience going in: zero**

<p align="center">
  <img src="renders/3D_render_iso.png" width="70%" alt="3D render of WCR main board">
</p>

## Board specification

| Parameter | Value |
|---|---|
| Size | **70.5 × 85.0 mm** (fits JLCPCB's ≤ 100 × 100 mm price tier) |
| Layers | **4**, 1.6 mm FR-4, 1 oz outer / 0.5 oz inner, ENIG |
| Stackup | **L1 F.Cu** signal + parts · **L2 In1.Cu solid GND** · **L3 In2.Cu +24 V pour** · **L4 B.Cu** signal + GND fill |
| Footprints | 113 on the main board (the 3 IR sensor breakouts live on their own PCBs) |
| Nets / vias / track segments | 96 / 122 / 1,063 |
| Min track / via | 0.25 mm / 0.3 mm drill (0.6 mm pad) for signal vias; 0.4 mm drill (0.8 mm pad) for power vias |
| DRC | **0 unconnected pads**, 0 routing errors (remaining items are documented connector/footprint-internal exclusions) |

## Layer-by-layer copper

| L1 — F.Cu (top signal + pours) | L2 — In1.Cu (solid GND) |
|---|---|
| [![F.Cu](renders/layers/L1_F.Cu_signal_top.png)](renders/layers/L1_F.Cu_signal_top.svg) | [![In1.Cu](renders/layers/L2_In1.Cu_GND_plane.png)](renders/layers/L2_In1.Cu_GND_plane.svg) |
| **L3 — In2.Cu (+24 V plane)** | **L4 — B.Cu (bottom, mirrored view)** |
| [![In2.Cu](renders/layers/L3_In2.Cu_24V_plane.png)](renders/layers/L3_In2.Cu_24V_plane.svg) | [![B.Cu](renders/layers/L4_B.Cu_bottom.png)](renders/layers/L4_B.Cu_bottom.svg) |

The dark rectangle visible on every layer is the **ESP32 antenna keepout** (`ESP_ANTENNA_AREA`, 6 × 18 mm), cleared on **all four copper layers** and extended to the board edge so the PCB trace antenna isn't detuned.

| Top + bottom routing with silkscreen | Front fab/courtyard (placement) view |
|---|---|
| [![combined](renders/layers/Top_plus_Bottom_copper_with_silk.png)](renders/layers/Top_plus_Bottom_copper_with_silk.svg) | [![assembly](renders/layers/Front_assembly_view.png)](renders/layers/Front_assembly_view.svg) |

## 3D renders

| Top | Bottom |
|---|---|
| ![top](renders/3D_render_top.png) | ![bottom](renders/3D_render_bottom.png) |

> Some third-party 3D models aren't in KiCad's stock library, so a few parts render as bare footprints: the ESP32-S3 module, USB-C receptacle, barrel jack, buzzer, 74LVC2T45, and L1.

## Layout in progress (screenshots from my screen)

| Early placement with ratsnest | Routing in progress (F.Cu) |
|---|---|
| ![placement](renders/IMG_5043.jpg) | ![routing](renders/IMG_5062.jpg) |

---

## Design decisions (pre-layout planning, Groups A–D)

Before placing a single part I wrote four planning docs ([`pre_layout_planning/`](pre_layout_planning/)), then audited them once.

### A — Envelope: stackup and trace widths
- **Why GND on L2:** above ~100 kHz, return current follows the path of **least inductance**, which is the plane directly under the trace. The 570 kHz buck and the fast motor-PWM edges both need a tight return, so L2 is one **continuous, unsplit** GND plane about 0.2 mm under L1 (JLC04161H-7628 stackup).
- **Why no split islands on L3:** a split plane breaks return paths and starves thermal vias. Instead, +24 V is the dominant L3 pour and 5 V / 3.3 V are routed as wide local copper.
- **L3 self-heating check:** inner 1 oz copper is 0.48 mΩ/□. A ~5 □ pour gives ≈ 2.4 mΩ, and (3.75 A)² × 2.4 mΩ ≈ **34 mW**, which is negligible. The real heat sources are the IC packages, which is why thermal vias land on GND.
- **Net classes (IPC-2221):**

| Class | Width | Clearance | Nets |
|---|---|---|---|
| Power_HV | 0.8 mm | 0.3 mm | +24V, +24V_RAW, PH/SW nodes, motor outputs |
| Power_LV | 0.4 mm | 0.2 mm | +5V, +3.3V, BAT_OUT_NODE |
| Default | 0.25 mm | 0.15 mm | All signals |

- **Inverted rule for switch nodes:** the PH/SW copper is kept **as small as possible**, not wide. It's a high-dv/dt antenna, so current capacity isn't the concern there.
- **USB:** at full speed (12 Mb/s), short D+/D− routing with a B.Cu crossover is enough. No formal 90 Ω impedance control for V1.

### B — Electrical integrity: grounding and critical loops
- **Single GND plane, partitioned by *placement*, not by cutting copper** (no star ground).
- **Place-first priority:** (1) TPS54331 input hot loop (C_IN → VIN → PH → D2 → GND), (2) DRV8874 VM decoupling, (3) CN3704 P-FET/diode/inductor loop.

### C — Library / DFM
- Every capacitor's working voltage was derived from its net (for example, 10 µF parts on 24 V-adjacent nodes were upgraded to **50 V**).
- Custom footprints were verified against the datasheets (CN3704 TSSOP-16, DRV8874 HTSSOP-16 PowerPAD, TPS54331 DDA, ESP32 module).
- JLCPCB DFM rules were entered into Board Setup.

### D — Documentation pack
Flat BOM, connector pinout table, and a **decap-to-IC-pin map** used to place every bypass cap ([`WCR_Phase5_GroupD_DocPack.md`](pre_layout_planning/WCR_Phase5_GroupD_DocPack.md)).

## Placement zoning

| Zone | Parts | Location |
|---|---|---|
| **Noisy** | TPS54331, CN3704, DRV8874 ×2, L1, L_CHG1, Q1, F1, D1 | Top-right |
| **Quiet** | TSOP38238, IR sensor connectors and pull-ups | Left edge |
| **Neutral** | ESP32-S3, AMS1117, 74LVC2T45, USB-C, buttons | Bottom-center |

**Verified distances:** U1 buck ← C_BOOT 3.5 mm, ← C_IN 5.7 mm (≈ 1.7 mm edge-to-edge), ← D2 7.8 mm · DRV8874 ← VM bypass 2.55 mm, ← bulk 3.35 mm · **ESP32 > 46 mm from every noisy IC** · minimum noisy↔quiet spacing 22.7 mm.

**Thermal:** the exposed pads under the TPS54331 and both DRV8874s are stitched with vias to the L2 GND plane and L4 GND fill. The board was ordered with **resin-plugged vias** so solder doesn't wick away from the thermal pads during reflow.

**Mounting:** there was only room for **one M3 non-plated hole** (top-middle, copper keepout on all layers). The plan was to combine it with a printed **edge slot in the chassis** to stop rotation, giving effective 3-point constraint without enlarging the board.

## DRC

| Report | Result |
|---|---|
| [`DRC_PADS_pre_fix.rpt`](drc_reports/DRC_PADS_pre_fix.rpt) | Pre-fix pass: pad/clearance issues worked through |
| [`DRC_PHASE_5.rpt`](drc_reports/DRC_PHASE_5.rpt) | End of Phase 5: **0 unconnected**, 20 items excluded |
| [`DRC_1_FINAL_PCB.rpt`](drc_reports/DRC_1_FINAL_PCB.rpt) / [`DRC_FREASH.rpt`](drc_reports/DRC_FREASH.rpt) | Final: **0 unconnected pads, 0 footprint errors**. The remaining 14–16 items are all inside the USB-C J9 footprint (adjacent NC VBUS pads read as "shorting", NPTH hole clearance) |

> Re-running DRC under **KiCad 10** (as done for this repo) still reports **0 unconnected pads**, but adds ~93 `lib_footprint_mismatch` warnings because KiCad's stock footprint libraries changed between versions. Open the project in KiCad 9.0.x to match the original reports.

**Excluded items, with reasons:** starved thermal spokes on U1/U6/U8 sub-pads (connection exists), USB-C footprint geometry (industry-standard XKB part), cosmetic courtyard issues on the custom DRV8874 footprint, a modified ESP32 footprint (antenna keepout), and a silkscreen text height 0.0126 mm under the minimum.

## IR sensor breakout boards

<img src="ir_sensor_breakout/WCR_IR_Sensor_Breakout_1st_VARIATION.png" width="300" align="right" alt="IR breakout render">

The TCRT5000L edge sensors have to sit **3–5 mm above the glass on the chassis skirt**, not on the main board. Each one gets a tiny breakout PCB with a TCRT5000L, a 1 kΩ LED resistor, and a 3-pin JST-XH that cables back to the main board (J4/J6/J7 in the schematic).

| | Variant 1 | Variant 2 |
|---|---|---|
| Size | 12 × 16 mm | 11 × 15.5 mm |
| JST orientation | Top (sensor faces down) | Bottom (for wall-constrained mounts) |

Pinout: `1 = +5 V (IR LED via 1 k)`, `2 = GND`, `3 = IR_SENS_x` (phototransistor collector, **pulled up to 3.3 V on the main board** to protect the ESP32 ADC).

<br clear="right">

## Files

| Path | Contents |
|---|---|
| [`kicad_project/`](kicad_project/) | **Complete KiCad project**: `.kicad_pro`, root and 4 sub-sheets, `.kicad_pcb`, and `WCR_CUSTOM_LIBS/` (custom symbols/footprints/3D: CN3704, DRV8874 PWP, TPS54331 DDA, ESP32-S3, AO3407A/AO4407A, SMBJ24A, TSOP38238, TCRT5000, 74LVC2T45, inductors, buzzer). Open `KICAD_WCR_FINAL_FILES_PCB_CREATION.kicad_pro` |
| [`ir_sensor_breakout/`](ir_sensor_breakout/) | Breakout schematic + both PCB variants |
| [`renders/`](renders/) | 3D renders, per-layer SVG/PNG plots, layout screenshots |
| [`pre_layout_planning/`](pre_layout_planning/) | Group A (envelope), B (integrity), C (library/DFM), D (doc pack), and the combined reference |
| [`WCR_Phase5_Layout_COMPLETE.md`](WCR_Phase5_Layout_COMPLETE.md) | Phase 5 completion record and 3-tier audit (netlist ↔ PCB, electrical, functional blocks) |
| [`drc_reports/`](drc_reports/) | DRC history |
