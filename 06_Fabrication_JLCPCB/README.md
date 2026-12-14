# 06 — Fabrication: JLCPCB

[← 05 PCB Layout](../05_PCB_Layout_KiCad_Pcbnew/README.md) · [Main README](../README.md) · Next: [07 — Stencil & Reflow →](../07_Stencil_and_Reflow_Assembly/README.md)

**Dates:** July 1 to 12, 2026 · **Full order record:** [`WCR_Phase6_OrderRecord.md`](WCR_Phase6_OrderRecord.md)

| Bare boards as received from JLCPCB (Sorry forgot to take photo before stencil/paste step was excited) | |
|---|---|
| <img src="../07_Stencil_and_Reflow_Assembly/media/IMG_5196.jpg" width="380"> | <img src="../07_Stencil_and_Reflow_Assembly/media/IMG_5198.jpg" width="380"> |

## PCB order specification

| Parameter | Choice | Why |
|---|---|---|
| Layers / size / qty | 4 / 70.5 × 85.0 mm / 5 pcs | |
| Thickness / material | 1.6 mm FR-4 | |
| **Stackup** | **JLC04161H-7628** | L1–L2 prepreg ≈ 0.2028 mm, matching the "GND plane right under the top layer" assumption. I didn't pay for the tighter 3313 stackup because no calculated EMI budget justified it |
| **Surface finish** | **ENIG** (not HASL) | Flat pads reduce voiding under the exposed thermal pads (TPS54331 DDA, 2× DRV8874 PWP) and the 0.5 mm-pitch VSSOP |
| Copper | 1 oz outer / 0.5 oz inner | |
| **Via covering** | **Plugged** (free upgrade from tented) | Resin-plugged via-in-pad stops solder wicking off the thermal pads during reflow |
| Color | Green | Best contrast for inspecting solder joints |
| Electrical test | Flying probe (+$3) | Cheap insurance on the 24 V input and the dual motor-driver stage |
| Silkscreen | Reference text removed; polarity marks, pin-1 dots, and connector keying kept | There was no room for refdes. The [interactive BOM](#interactive-bom) replaces it |
| Skipped | Gold fingers, castellations, impedance control, etc. | No named failure mode on this board |

## Stencil order

| Field | Value |
|---|---|
| Type | **Framed, laser-cut, electropolished, top side only** |
| Thickness | **0.12 mm** (good for 0603 passives + 0.5 mm-pitch VSSOP + HTSSOP thermal pads) |
| Nano-coating | Yes (+$3). Planned prints (practice + 5 boards) exceed the ~5 prints an uncoated stencil lasts before degrading |
| Fiducials | **None in the design.** Aligned by hand with a hinge-tape method instead of reopening the layout |
| Note to fab | *"Follow the solder paste layer only; ignore differences between the mask and paste layers."* |

## As-ordered BOM (key parts, with LCSC numbers)

| Ref | Part | LCSC |
|---|---|---|
| U5 | ESP32-S3-WROOM-1-N8R2 | C2913204 |
| U6, U8 | DRV8874PWPR | C1855818 |
| U1 | TPS54331DDA | C1355528 |
| U3 | CN3704 | C51659 |
| U2 | AMS1117-3.3 | C6186 |
| U4 | SN74LVC2T45DCUR | C15741 |
| U7 | TSOP38238 | C141632 |
| Q1 / Q_CHG1 / Q2, Q_SPRAY1 | AO4407A / AO3407A / AO3400A | C16072 / C15155 / C20917 |
| D1 / D2… / D_ORING1 | SMBJ24A / SS34 / SS54 | C19077578 / C7420365 / C22452 |
| L1 / L_CHG1 | 6.8 µH YNR6045 / 22 µH SL1040 | C341066 / C22463840 |
| J1 / J3 | Barrel jack / USB-C 16P | C3096093 / C393939 |

Full list: [`production_files/BOM-…csv`](production_files/BOM-KICAD_WCR_FINAL_FILES_PCB_CREATION.csv) (55 lines). Pick-and-place: [`production_files/CPL-…csv`](production_files/CPL-KICAD_WCR_FINAL_FILES_PCB_CREATION.csv) (103 placements).

**BOM decisions made at order time:**
- Parts selection set to **"By Customer"** so JLCPCB couldn't swap in lookalikes (DDA vs DR package, SS54 vs SS34, the genuine TI DCUR level shifter).
- The **10 µF caps on 24 V-adjacent nodes were changed to 50 V** (C440198). 25 V parts there would have been over-stressed.
- **C_COMP2 10 pF must be C0G** (it's a compensation pole, so a drifting dielectric is unacceptable).
- **R_SNS 100 mΩ is 1206**, ordered separately from the 0603 resistor kit. R_FB1 105 k and R_COMP1 66.5 k are non-E24 values, also ordered separately.
- L_CHG1 was substituted with a molded SL1040-220M (DCR matched at 66 mΩ; Isat not fully verified, which I logged as an open item).

## Interactive BOM

[`interactive_bom_ibom.html`](interactive_bom_ibom.html) is a KiCad InteractiveHtmlBom export. Download it and open it in a browser. Click any BOM line to highlight where the part goes on the board. **This was my placement guide during hand assembly**, since the silkscreen has no reference designators (see the laptop screen in [section 07](../07_Stencil_and_Reflow_Assembly/README.md)).

## Files

| Path | Contents |
|---|---|
| [`gerbers_as_ordered/`](gerbers_as_ordered/) | Gerber X2 layers (Cu ×4, mask, paste, silk, edge) + PTH/NPTH Excellon drills + drill maps |
| [`KICAD_…_70.5x85.0mm_for_JLCPCB.zip`](KICAD_WCR_FINAL_FILES_PCB_CREATION_70.5x85.0mm_for_JLCPCB.zip) | Upload-ready Gerber zip (Protel extensions: GTL/GL2/GL3/GBL…) |
| [`production_files/`](production_files/) | JLCPCB BOM + CPL CSVs, plus the Gerber zip produced by the JLCPCB KiCad plugin |
| [`Assembly_Drawing.pdf`](Assembly_Drawing.pdf) | Assembly drawing |
| [`interactive_bom_ibom.html`](interactive_bom_ibom.html) | Interactive BOM |
| [`WCR_Phase6_OrderRecord.md`](WCR_Phase6_OrderRecord.md) | Full order record: spray-pump addition, mounting strategy, every locked part number, stencil spec, shipping notes, open items, reflow tooling checklist |
