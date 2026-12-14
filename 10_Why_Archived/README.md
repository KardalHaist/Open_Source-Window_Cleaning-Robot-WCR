# 10 — Why This Project Is Archived

[← 09 AI Workflow](../09_AI_Workflow_Claude_Code_and_Audits/README.md) · [Main README](../README.md)

> **Status: 🗄️ Archived.** The electronics were designed, fabricated, and assembled, and the chassis was printed. But once everything was together, **the robot could not maintain suction on a window.** The two root causes were the **total weight of the components** and the **porosity of the FDM-printed parts**. I've moved the project into my archive. It didn't reach its goal, but it taught me more than any class project so far.

## What happened

After assembly, the blower couldn't build and hold enough pressure difference inside the printed chamber to keep the robot pinned to vertical glass. Two problems compounded each other:

1. **Weight.** Everything the robot carries has to be held up by friction, and friction comes from suction. My build carried the WS7040 blower and its driver board, two JGY370 worm-gear motors, a 186 g 4S LiPo with its BMS, the main PCB, wiring, and a printed chassis with thick walls. All of that pushed the required suction up.
2. **Porosity.** FDM prints aren't airtight. Air leaks through the micro-gaps between extrusion lines, layer seams, and wall joints, so the printed chamber acted like a **continuous leak**. The blower spent its capacity moving leak air instead of building pressure.

## The physics: why both of these matter

### 1. How much suction a given weight needs

On vertical glass, the only thing holding the robot up is friction. The normal force comes from the pressure difference ΔP across the sealed pad area A:

```
N = ΔP · A              (suction normal force)
μ · N ≥ m · g           (friction must carry the weight)
⇒  ΔP_required = m · g / (μ · A)
```

With two pads of Ø ~106 mm (A ≈ 2·π·0.053² ≈ **0.0176 m²**, from the [rotating chamber](../08_Mechanical_Fusion360_and_3D_Prints/README.md)):

| Robot mass | ΔP needed at μ = 0.5 | ΔP needed at μ = 0.3 |
|---|---|---|
| 0.95 kg (the Chovery) | ~1,060 Pa | ~1,760 Pa |
| 1.5 kg | ~1,670 Pa | ~2,780 Pa |
| 2.0 kg | ~2,220 Pa | ~3,700 Pa |

*(μ for a microfiber pad on glass is assumed here for illustration; it drops sharply on damp glass.)* **ΔP_required scales linearly with mass.** Every extra 100 g raises it by roughly another 110–190 Pa. On top of that, the center of mass sits away from the glass, which creates a **peeling moment** (m·g·h) that tries to lift the top edge, so the real requirement is higher still.

### 2. How leaks set the pressure a blower can actually reach

A blower's rated pressure (6,500 Pa for the WS7040) is the **sealed, zero-flow** point. Any airflow moves it down its fan curve. The leak flow through an effective leak area A_leak behaves like an orifice:

```
Q_leak ≈ C_d · A_leak · √(2·ΔP / ρ)
operating point:  Q_fan(ΔP) = Q_leak(ΔP)
```

Using an idealized *linear* WS7040 curve (6,500 Pa sealed, 280 L/min open), C_d = 0.61, ρ = 1.2 kg/m³:

| Effective leak area | Operating ΔP | Leak flow |
|---|---|---|
| 5 mm² | ~6,070 Pa | 18 L/min |
| 20 mm² | ~4,960 Pa | 67 L/min |
| 40 mm² | ~3,800 Pa | 117 L/min |
| 80 mm² | ~2,300 Pa | 181 L/min |
| 150 mm² | ~1,080 Pa | 233 L/min |

Real small BLDC blowers fall off **much faster** than a straight-line curve, so these numbers are optimistic. The leak budget also has to cover the **pad skirt**, which is a *sliding* seal against glass and always leaks. Then add the FDM chamber:

- A porous printed wall leaks across its **whole surface area**. A tiny fraction of open area spread over a ~0.1 m² chassis is tens of mm² of effective leak, as large as the entire budget above.
- Every joint (lid to chamber, blower adapter, motor shaft pass-throughs, wire exits) adds more. The Chovery seals its volute with an **O-ring in a flange groove**.

**Put together:** more weight raises the pressure the robot *needs*, and porosity lowers the pressure the blower can *deliver*. Once those two lines crossed, no amount of PCB quality could make the robot stick.

## Why the Chovery works and my build didn't

| | Chovery CL-1 | My WCR |
|---|---|---|
| Shell | **Injection-molded ABS**, airtight | FDM print, porous unless sealed |
| Seals | O-ring at the volute; molded mating faces | Printed-on-printed joints |
| Impeller | CNC aluminum, backward-curved, matched to its volute | Off-the-shelf blower + adapter |
| Mass | 950 g total, with a 650 mAh UPS pack | Heavier parts throughout: 186 g battery alone, two 370-size worm motors, blower + separate driver board |

## What I'd do differently

1. **De-risk the physics first.** My gameplan put chassis and suction work (Phases 9–11) *after* the PCB. Next time I'd build a cheap **suction test rig first**: blower + printed chamber + bench supply + a pressure gauge + hanging weights on glass. Measure ΔP and holding force **before** designing electronics around it.
2. **Set a weight budget on day one** and track it per part, the same way I tracked the BOM count.
3. **Make the chamber airtight:** 4–6 perimeters and 100 % infill on pressure walls, tuned flow, PETG/ASA, then a **sealing coat** (epoxy such as XTC-3D, or a brush-on rubber coating). Use **gaskets/O-rings** at every joint. Or skip FDM for the pressure vessel entirely: resin print, vacuum-form, or mold it.
4. **Match the reference's power architecture more closely:** tethered 24 V as the primary supply with a *small* UPS pack, not a large battery.
5. **Add a pressure sensor.** The gameplan cut it as scope creep, but the Chovery has one ("vacuum pressure too low" and "air leakage" errors), and it would have measured this exact failure.

## What I learned

Even archived, this project took me through a full professional hardware cycle as a student:

- **Reverse engineering** a commercial product into measurable requirements
- **Power electronics** in practice: protected 24 V input, switching buck design with loop compensation (TI WEBENCH), a 4S charger with Kelvin sensing, an OR-ing UPS, H-bridges with thermal pads
- **Hierarchical schematic capture** in KiCad, and reading datasheets closely enough to catch abs-max and topology errors
- **My first 4-layer PCB:** stackups, return paths, net classes, placement zoning, antenna keepouts, thermal vias, DRC
- **DFM and fabrication:** Gerbers, BOM/CPL, stackup/finish/via-plugging choices, stencils
- **SMT assembly** by hand: stencil printing, hot-air reflow, microscope inspection
- **Using AI as an engineering tool with discipline:** scope locks, single-pass audits, netlist-grounded verification
- And the biggest lesson: **find the hardest physical risk first and test it cheaply.**

The files stay here as a complete record of the work. Anyone attempting a printed WCR can use the reverse-engineering data, the schematic, and the board, and avoid the suction trap.
