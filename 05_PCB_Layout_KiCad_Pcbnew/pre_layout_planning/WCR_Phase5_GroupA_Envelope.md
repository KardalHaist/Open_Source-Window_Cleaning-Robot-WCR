# WCR V1 — Phase 5 Pre-Layout
## GROUP A: Physical & Electrical Envelope

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 5 — PCB Layout (Pre-Layout Planning)
**Group:** A of D — Physical & Electrical Envelope
**Status:** 🟢 LOCKED — reference during KiCad PCB layout
**Depends on:** Audited schematic (Phase 4), 114-component netlist
**Feeds into:** Group B (Electrical Integrity), Group C (Library/DFM), Group D (Artifacts)

> Group A locks the box everything else fits inside. Decisions here cascade
> downstream: stackup sets trace-width math, which sets pour vs. trace decisions,
> which sets the floorplan.

---

# A1 — BOARD SIZE (ENVELOPE)

## Target

| Parameter | Value |
|---|---|
| **Target board size** | **85 × 70 mm** |
| **Allowed growth** | up to **90 × 70 mm** if placement gets cramped |
| **Hard ceiling** | 100 × 100 mm (JLCPCB cheap 4-layer tier limit — do NOT exceed) |
| **Shape** | Rectangular (matches oblong chassis cavity) |
| **Shrink policy** | Only at END of layout, if it falls out naturally. Do not optimize size during placement. |

## Why this number (area floor calculation)

Component-area method: sum component courtyards, divide by realistic
placement efficiency (hobby/hand-routable boards pack at 25–35%; the rest is
routing channels + keepouts + ESP32 antenna exclusion).

| Type | Qty | Area each (mm²) | Subtotal (mm²) |
|---|---|---|---|
| R (0603) | 41 | ~2.5 | 103 |
| C (mixed 0603 + bulk) | 32 | ~4 avg | 128 |
| U1 ESP32-S3-WROOM-1 | 1 | ~459 (18×25.5) | 459 |
| U3,4,5,7,8,9 ICs | 6 | ~30 avg | 180 |
| J connectors (JST-XH + USB-C) | 11 | ~50 avg | 550 |
| LED | 6 | ~3 | 18 |
| D / Q / OPT | 10 | ~8 | 80 |
| SW / L / PIEZO / F | 6 | ~40 avg | 240 |
| **Raw component area** | | | **~1,758 mm²** |

```
Board area needed ≈ 1758 / 0.30 (30% efficiency) ≈ 5,860 mm²
Square equivalent ≈ √5860 ≈ 76.6 mm/side
```

Check against targets:
- 85 × 70 = 5,950 mm² → ~1.5% margin over floor. Tight but workable.
- 90 × 70 = 6,300 mm² → ~7.5% margin. Growth hedge.
- Both well under 100×100 cheap-tier ceiling. ✓

## ⚠️ Open flags (do not lose)

- **Connectors set the PERIMETER, not the area.** 11 connectors = ~550 mm²
  (31% of all component area in 11 parts), all edge-placed for harness access.
  They may force one dimension longer than pure area math suggests. Watch
  perimeter length during placement.
- **114 components vs. gameplan scope of 32–48.** 2.4× overshoot. Likely the
  per-sheet audits counted every R/C while gameplan "~40" meant functional
  blocks. **Unresolved.** For AREA planning, sizing to 114 is the safe move
  (can't run out of room designing to the larger count). Flag for scope review.
- **Reference HD-MST-V2.3 main PCB dimension was NOT in Phase 1 doc** — only
  the chassis envelope (295×148×130mm). No measured board L×W exists to copy.
- **PCB cavity dimension in chassis is rough/unmeasured** — confirmed "not over
  100×100," roughly square-ish. Confirm exact cavity when Fusion files done.

---

# A2 — LAYER STACKUP (4-LAYER)

## Final stackup

| Layer | Role | Detail |
|---|---|---|
| **L1 (top)** | Components + signal + IC thermal copper | All parts here. Thermal pads pour to L1 copper. High-di/dt loops (buck input, motor decap) kept tight on L1. MOTOR_OUT routed here (outer = narrower). |
| **L2 (inner)** | **SOLID, UNINTERRUPTED GND plane** | One continuous pour, NO splits. Return reference for everything. Sits directly under L1 (~0.2mm prepreg) → tight return loops. |
| **L3 (inner)** | Power pours | **24V = dominant pour** (highest current — feeds 2× DRV8874 + WS7040). 5V / 3.3V as local copper / fat traces on same layer — NOT formal split islands. |
| **L4 (bottom)** | Signal + GND fill + thermal via landing | Remaining routing. Flood unused area with GND, stitched to L2. Thermal vias from L1 IC pads land in this GND fill. |

## Why GND on L2 (the critical EMI decision)

Governing principle: **return current at frequency follows the path of least
IMPEDANCE, not least resistance.** Above ~100 kHz that path = least loop
inductance = directly under the signal trace.

- Buck switches at hundreds of kHz; motor PWM has fast edges → returns want to
  hug the signal trace.
- Solid GND on L2, directly under L1 components, gives them that tight return.
- An earlier plan (power adjacent to components, GND pushed around) would have
  forced return detours → larger loops → radiated EMI. **Rejected.**

## Why NO formal split islands on L3

Two failure modes a split power plane creates:

1. **Split-plane return discontinuity** — a signal on L1/L4 whose return travels
   on L3 sees a GAP at an island boundary → return detours around the split →
   enlarged loop → radiation.
2. **Thermal via starvation** — IC thermal vias landing on a small 5V/3.3V
   island instead of a large pour = tiny heatsink area = hot IC.

**Resolution:** 24V as the dominant L3 pour; 5V/3.3V as local copper. Because L2
is solid GND directly under L1, most returns reference L2 anyway → L3 doesn't
need to be a perfect plane → split-plane problem sidestepped entirely.

## L3 thermal self-heating check (does the 24V pour cook?)

Concern: current-carrying pour dissipates I²R as heat.

```
Worst-case continuous bound: 3.75A (wall adapter ceiling — pour can't carry
more than the source provides continuously)

Inner-layer 1oz copper sheet resistance:
  R_sheet = ρ/t = 1.68e-8 / 35e-6 = 4.8e-4 Ω/sq ≈ 0.48 mΩ/square

Pour ≈ ≤5 squares end-to-end (wide copper, not a trace):
  R_pour ≈ 5 × 0.48 mΩ = 2.4 mΩ (generous; real pour lower)

P = I²R = (3.75)² × 2.4e-3 = 14.06 × 0.0024 ≈ 0.034 W = 34 mW
```

**Verdict: 34 mW across a board-sized pour is thermally negligible** (~0.5% of
the ~6W total system dissipation). Even at a 6.6A simultaneous-peak transient,
P scales to ~0.10W — still negligible. **Pour is fine regardless. ✓**

**Real heat sources are the ICs, not the pour** (this is a LAYOUT problem, not a
stackup problem):

| Source | Heat origin |
|---|---|
| TPS54331 buck | Switching + conduction loss in package |
| DRV8874 ×2 | RDS(on) × motor current, in package |
| AMS1117 LDO | (Vin−Vout)×I dropped as heat — SOT-223 back-tab is only heatsink |

→ These vent through thermal pads → L1 copper → vias → GND fill on L2/L4.
This is WHY GND is on L2 and GND fill + via landing is on L4.

---

# A3 — NET CLASSES & TRACE-WIDTH BUDGET (IPC-2221)

## Source currents

| Load | Current | Source / condition |
|---|---|---|
| WS7040 blower — free-blowing | **2.7 ±10% A → 3.0A design** | Datasheet (port fully open = MAX current) |
| WS7040 — at working point (4kPa) | 1.9 ±10% A | Datasheet (normal running) |
| WS7040 — static pressure (closed) | 0.8 ±15% A | Datasheet (deadheaded = MIN) |
| JGY370 worm-gear motor — stall | **1.8 A** (per motor) | User-provided |

**Key insight — blower MAX is free-blowing, not blocked:** a centrifugal blower
draws the MOST current with the outlet OPEN (2.7A), least when blocked (0.8A).
On a window robot the adhesion seal is never perfectly closed — when the robot
lifts, breaks seal, or crosses a frame, the blower heads toward free-blowing.
**This is a normal operating transient, so 3.0A (2.7A +10%) is the continuous
design current for the blower branch, not an edge case.**

## 24V budget summary

| Branch | Design current | Notes |
|---|---|---|
| WS7040 blower | 3.0A | free-blowing + 10% |
| JGY370 ×2 stall | 3.6A (1.8A each) | both stalled |
| **Simultaneous worst-case peak** | **6.6A** | exceeds 3.75A adapter ×1.76 — TRANSIENT only, battery backstops |
| **Realistic steady-state** | ~2.5–2.9A | blower working-pt 1.9A + 2 motors running ~0.3–0.5A each — inside adapter ✓ |

⚠️ Traces must survive worst-case BRANCH current (a stalled motor pulls 1.8A
through its trace until firmware/thermal reacts), even though the simultaneous
6.6A peak is not continuous.

## IPC-2221 method

```
A = (I / (k · ΔT^0.44))^(1/0.725)   [mils²]
W = A / (1.378 · t_oz)              [mils],   1oz → t_oz = 1

k = 0.024 (internal/inner layer — can't shed heat to air)
k = 0.048 (external/outer layer)
ΔT = 10°C rise budget
Inner layer needs ~1.4× the width of outer for the same current.
```

## Net class table — FINAL

| Net class | Members | Design current | Inner-layer W | Outer-layer W | Implementation |
|---|---|---|---|---|---|
| **POWER_24V** | 24V bus, blower feed, motor VM | 3.0A | **3.56 mm** | 1.37 mm | **L3 pour — never route as trace** |
| **MOTOR_OUT** | DRV8874 OUT→JGY370, per branch | 1.8A | 1.76 mm | **0.68 mm** | Top-layer fat trace (prefer) or short pour |
| **POWER_5V** | TPS54331 out → loads | ~1.5A * | 1.37 mm | 0.53 mm | Pour or ≥0.6mm trace |
| **POWER_3V3** | AMS1117 out → MCU/logic | ~0.5A * | 0.30 mm | 0.12 mm | 0.4mm trace, generous |
| **SWITCH_NODE** | TPS54331 SW, CN3704 sw node | EMI, not current | keep SHORT & SMALL | — | Minimize copper area — see warning |
| **USB_DIFF** | J9 D+ / D− | impedance | matched pair | — | See USB note — no formal 90Ω needed |
| **SIGNAL** | everything else | <0.1A | 0.25mm (DRC floor) | 0.25mm | KiCad default |

`*` 5V/3V3 currents are ESTIMATES — measured rail loads not yet finalized.
1.5A / 0.5A are placeholders (ESP32-S3 peaks ~0.5A on WiFi TX alone).
**FLAG: verify rail budgets before finalizing 5V/3V3 widths.**

## Calculated widths (raw, all conditions)

```
Blower 3.0A    inner: 140.0 mils = 3.56 mm   outer: 53.8 mils = 1.37 mm
Motor  1.8A    inner:  69.2 mils = 1.76 mm   outer: 26.6 mils = 0.68 mm
5V     1.5A    inner:  53.8 mils = 1.37 mm   outer: 20.7 mils = 0.53 mm
3V3    0.5A    inner:  11.8 mils = 0.30 mm   outer:  4.5 mils = 0.12 mm
Signal 0.1A    inner:   1.3 mils = 0.03 mm   outer:  0.5 mils = 0.01 mm
```

## Practical design widths (rounded up for margin — USE THESE)

| Net | Width to design with | Layer preference |
|---|---|---|
| POWER_24V | **Pour only.** If unavoidable stub: ≥2.0mm | L3 |
| MOTOR_OUT | **0.8mm** (top/outer) / 1.8mm if forced inner | Top preferred |
| POWER_5V | **0.6mm** trace or pour | any |
| POWER_3V3 | **0.4mm** | any |
| SIGNAL | **0.25mm** default | any |

## ⚠️ SWITCH_NODE — the inverted rule

Every other class says "make it wide enough." SWITCH_NODE says the OPPOSITE:
**make it as SMALL as possible.** It is the high-dv/dt node on the buck.
Widening it increases capacitance to the GND plane below and turns it into a
radiating antenna. Keep copper area minimal; route short and direct from
TPS54331 SW pin to the inductor.

## USB_DIFF — decision: NO formal impedance control for V1

**Decision: route D+/D− as a short, tightly-coupled, length-matched parallel
pair on top layer. Do NOT do formal 90Ω differential impedance control.**

Rationale (physics):
- Impedance control only matters when the trace is "electrically long" — length
  > ~1/6 of the signal rise-time wavelength.
- ESP32-S3 native USB = **full-speed, 12 Mbps**, rise time ~4–5ns →
  critical length ~15–25cm. The D+/D− run is a few cm → electrically short →
  just a wire → impedance control does nothing measurable.
- 90Ω control WOULD matter at USB 2.0 high-speed (480 Mbps, ~1cm critical
  length), which the ESP32-S3 does not do, and which is out of V1 scope.
- Keeping the pair grouped + matched-length + tightly coupled is good practice
  and costs nothing — that part IS done. The stackup-dependent 90Ω calc is the
  part being skipped.

---

# GROUP A — LOCKED DECISIONS SUMMARY

| # | Decision | Value |
|---|---|---|
| A1 | Board size target | 85×70mm (grow to 90×70 if cramped; ≤100×100 hard) |
| A1 | Shape | Rectangular |
| A1 | Shrink timing | End of layout only |
| A2 | Layers | 4 |
| A2 | L1 | Components + signal + IC thermal copper |
| A2 | L2 | Solid uninterrupted GND (the EMI-critical choice) |
| A2 | L3 | 24V-dominant power pour, no formal split islands |
| A2 | L4 | Signal + GND fill + thermal via landing |
| A2 | L3 pour thermal | 34mW — negligible, cleared |
| A3 | POWER_24V | L3 pour (3.0A, would be 3.56mm as trace) |
| A3 | MOTOR_OUT | 0.8mm top-layer (1.8A stall) |
| A3 | POWER_5V | 0.6mm (~1.5A est) |
| A3 | POWER_3V3 | 0.4mm (~0.5A est) |
| A3 | SWITCH_NODE | minimize copper — inverted rule |
| A3 | USB_DIFF | matched pair, no formal 90Ω |
| A3 | SIGNAL | 0.25mm default |

# OPEN FLAGS TO CARRY FORWARD

1. **114 vs 32–48 component count** — scope discrepancy, unresolved. Area sized to 114 (safe).
2. **5V / 3V3 rail currents are estimates** — verify measured loads before locking those widths.
3. **PCB cavity exact dimensions** — confirm from Fusion when chassis files done.
4. **Connector perimeter** — 11 edge connectors may drive one board dimension longer than area math.
5. **Mounting holes** — deferred, clarify later.
6. **Connector XY positions** — deferred to PCB-editor stage (Fusion not done).

# NEXT (GROUP B — Electrical Integrity Strategy)
- B4: Grounding / return-path strategy (builds on L2 solid GND)
- B5: Critical power-loop identification & place-first list
  (TPS54331 hot loop, CN3704 charger loop, DRV8874 VM decap + sense, antenna keepout)

*Document: WCR_Phase5_GroupA_Envelope.md — combine with B/C/D deliverables at phase end.*
