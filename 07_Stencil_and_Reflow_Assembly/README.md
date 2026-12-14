# 07 — Stencil & Reflow Assembly

[← 06 Fabrication](../06_Fabrication_JLCPCB/README.md) · [Main README](../README.md) · Next: [08 — Mechanical →](../08_Mechanical_Fusion360_and_3D_Prints/README.md)

**Summer 2026.** Assembling a 4-layer board with HTSSOP thermal pads, a 0.5 mm-pitch VSSOP, an ESP32 module, and ~70 0603 passives using a **JLCPCB framed stencil, solder paste, a rubber kitchen spatula as the squeegee, and a hot-air rework station.**

<p align="center">
  <img src="media/IMG_5201.jpg" width="55%" alt="Assembled WCR board">
  <br><sub>Main board after reflow: ESP32-S3-WROOM-1 (N8R2), USB-C, both DRV8874s, the CN3704 charger and 22 µH inductor, the TPS54331 buck and 6R8 inductor, SS54/SMBJ diodes, AO4407A. The JST headers, barrel jack, bulk cap, and buzzer are through-hole parts, hand-soldered afterward.</sub>
</p>

## Process

### 1. Set up and align the stencil

<img src="media/IMG_5195.jpg" width="48%"> <img src="media/IMG_5196.jpg" width="48%">

- The board and framed stencil are taped down to a cutting mat on the bench.
- **The design has no fiducials**, so alignment was by eye, using the **hinge-tape method** planned in the order record: line up the apertures with the pads (the ESP32 ground-pad grid and the HTSSOP thermal pads make good references), then tape one edge so the stencil can flip up and back down in the same position.
- The KiCad project stays open on the monitor for cross-checking.

### 2. Print the paste with a rubber kitchen spatula

<img src="media/IMG_5197.jpg" width="48%"> <img src="media/IMG_5200.jpg" width="48%">

- Paste was spread across the stencil with a **flexible rubber kitchen spatula** instead of a dedicated squeegee. The goal is to fill every aperture and leave the stencil's top surface scraped clean, then lift the stencil straight up so the deposits don't smear.
- **Right image:** USB-microscope view of the printed paste on a **DRV8874 HTSSOP-16 footprint**. You can see 16 well-defined pin deposits plus the **thermal-pad deposit**, which JLCPCB's default aperture treatment reduces so the part doesn't float on too much paste. The resin-plugged vias under that pad keep the paste from wicking down.

### 3. Place parts using the interactive BOM

<img src="media/IMG_5199.jpg" width="55%">

- The silkscreen has **no reference designators** (there wasn't room), so placement was guided by the **[interactive HTML BOM](../06_Fabrication_JLCPCB/interactive_bom_ibom.html)** on the monitor, which highlights each part's location as you step through the BOM.
- A **USB microscope on a boom stand** feeding the laptop let me check polarity (diodes, tantalum, LEDs), pin 1 on the ICs, and centering of the 0.5 mm-pitch U4 (74LVC2T45 VSSOP-8).
- 0603 capacitors aren't marked, so the iBOM's per-value grouping is what keeps them from getting mixed up.

### 4. Hot-air reflow

A hot-air reflow goes through the classic profile stages: **preheat** (warm the whole board and activate the flux), **soak**, **reflow** (paste goes liquid and wets, and surface tension pulls parts square onto their pads), then **cool** without disturbing the board.

What mattered on this board:
- **Thermal pads first, and longer.** The DRV8874/TPS54331 exposed pads and the ESP32 module's ground pads sit on a 4-layer board with solid inner planes that soak up heat. They need more heat and time than a 0603 resistor next to them. Preheat the whole area, then focus the nozzle.
- **Keep airflow moderate.** Too much flow blows 0603 parts off their pads before the paste wets.
- **Watch for self-centering.** When the paste goes liquid, parts visibly snap into alignment. That's the cue to move on.
- **The ESP32 module has a metal shield.** Keep the heat even so the module's internal parts don't reflow and shift.

### 5. Inspection and touch-up

Under the microscope I checked for **bridges** (especially the HTSSOP and VSSOP pins), **tombstoned** 0603s, insufficient wetting on the inductor terminals, and **polarity**. The fix-up kit: flux, solder wick, fine-tip iron, 99 % IPA, and lint-free wipes.

Then the through-hole parts went in by hand: JST-XH connectors, barrel jack, 100 µF bulk electrolytic, and the TMB12A05 buzzer.

## Tooling used

| Tool | Notes |
|---|---|
| JLCPCB framed stencil | 0.12 mm, laser-cut, electropolished, nano-coated, top only |
| Solder paste | Applied through the stencil |
| **Rubber kitchen spatula** | Used as the squeegee |
| Hot-air rework station | Reflow and rework |
| USB microscope on a boom stand | Paste-print and joint inspection |
| Painter's tape / Kapton | Hinge-aligning the stencil, masking |
| Non-magnetic fine tweezers, flux, wick, IPA | Placement and cleanup |

## Takeaways

- **Fiducials are cheap, and alignment by eye is slow.** Next board gets 3 fiducials.
- **Leave room for reference designators**, or at least use a fab layer. The iBOM saved the build, but it's slow.
- **Check the silkscreen layer before export.** A stray `Designator442` text field made it onto the boards (visible in the photos).
- **A 4-layer board with inner planes needs a real preheat.** A hot-air nozzle alone fights the plane's thermal mass.
- The paste prints on fine-pitch footprints came out crisp on the first boards, so the 0.12 mm thickness and default aperture reduction were good choices.
