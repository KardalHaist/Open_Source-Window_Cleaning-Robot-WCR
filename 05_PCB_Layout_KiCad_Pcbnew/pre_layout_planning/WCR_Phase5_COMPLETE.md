# WCR V1 — Phase 5 Pre-Layout
## COMPLETE REFERENCE: Groups A / B / C / D

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 5 — PCB Layout (Pre-Layout Planning)
**Status:** 🟢 ALL GROUPS COMPLETE — zero open flags across all tasks
**Groups:** A (Envelope) | B (Electrical Integrity) | C (Library/DFM) | D (Documentation Pack)
**Component count:** 114 (full netlist)
**Board target:** 85×70mm, 4-layer, 1oz outer / 0.5-1oz inner, 1.6mm

> This document is the single reference to bring into KiCad layout.
> Dependency order: A locks the box → B defines current flow → C locks parts/DFM → D packages for layout.
> Nothing in this document changes an upstream decision; all decisions are locked.

---

# TABLE OF CONTENTS

- GROUP A: Physical & Electrical Envelope (A1 board size, A2 stackup, A3 net classes)
- GROUP B: Electrical Integrity (B4 grounding, B5 place-first loops + floorplan)
- GROUP C: Library / Data Correctness (C6 per-sheet audits x4, C7 DFM rules)
  - Sheet 1: PWR_Rails
  - Sheet 2: MCU_Peripherals
  - Sheet 3: Battery_Charger
  - Sheet 4: Motor_Sensing
  - Board-wide summary
  - C7: JLCPCB DFM rules + net-class table
- GROUP D: Pre-Route Artifacts (D8.1 BOM, D8.2 pinout, D8.3 decap map)
- PHASE 5 COMPLETE: summary table + before-layout to-do

---

# ═══════════════════════════════════════════════════════
# GROUP A — PHYSICAL & ELECTRICAL ENVELOPE
# ═══════════════════════════════════════════════════════

**Status:** 🟢 LOCKED
**Depends on:** Audited schematic (Phase 4), 114-component netlist
**Feeds into:** B, C, D

> Group A locks the box everything else fits inside. Decisions here cascade
> downstream: stackup sets trace-width math → pour vs. trace decisions → floorplan.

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


# ═══════════════════════════════════════════════════════
# GROUP B — ELECTRICAL INTEGRITY STRATEGY
# ═══════════════════════════════════════════════════════

**Status:** 🟢 LOCKED
**Depends on:** Group A (L2 solid GND plane locked)
**Feeds into:** Floorplan / placement order in actual layout

> Group B defines how current flows and returns within the envelope Group A set.
> The grounding decision (B4) dictates WHERE the B5 loops sit — together they
> become the literal placement order.

---

# B4 — GROUNDING / RETURN-PATH STRATEGY

## Decision: SINGLE continuous L2 GND plane, partitioned by PLACEMENT — NOT star ground

**Star grounding was considered and REJECTED.** This reverses an in-session
proposal to add it; the gameplan already lists "Star-ground formal
partitioning" in the OUT column, and the override did not clear the
named-failure-mode bar. The technical basis below is why the gameplan is right.

## Why NOT star ground (the physics)

Star grounding (single-point, separate returns meeting at one node) is a
**low-frequency analog technique** — correct below ~1MHz (audio, precision DC,
mains). It works because at low frequency, return current follows least
**resistance**, controllable with separate wires to a star point.

**This board is the opposite regime.** Noise sources:

| Source | Frequency content |
|---|---|
| TPS54331 buck | hundreds of kHz switching → harmonics into tens of MHz |
| DRV8874 ×2 motor PWM | fast switching edges → MHz harmonics |
| ESP32-S3 | 2.4GHz radio + high-speed digital |

At these frequencies, return current follows least **IMPEDANCE** = least loop
inductance = **directly under the trace through nearest ground copper.**

```
Loop inductance L ∝ area enclosed by forward + return current
Radiated emission ∝ L · (di/dt)
```

- **Solid plane** → return images directly under signal → minimum loop area →
  minimum L → minimum radiation. ✓
- **Star ground** → forces HF return on a long defined path to the star point →
  LARGER loop area → MORE radiation at this board's actual frequencies. ✗

**A star ground would make EMI worse, not better, on a switching/RF board.**

## What Task 4 actually is — partition by placement, not by splitting copper

The instinct behind "quiet return for ADC/IR" is legitimate. The correct fix is
NOT a separate ground net — it's controlling WHERE return currents flow on ONE
continuous plane, by placing noisy and quiet circuits in separate board regions.

| Approach | What it means | Verdict |
|---|---|---|
| Star ground | Physically separate GND nets joined at one point | ✗ Wrong regime |
| **Partitioned single plane** | One solid L2 GND, no splits; noisy vs. quiet circuits placed APART so returns don't share copper | ✓ Correct |

Same plane, zero splits. Motor/buck return current physically flows in one
region; ADC/IR return flows in another — because you PLACED them apart. Quiet
reference achieved without breaking the plane (which would reintroduce the
split-plane return-discontinuity problem from Group A).

## Board-region partition map (placement intent)

### NOISY region (power-return) — keep clustered, away from quiet region
Return currents here are large and/or fast-switching:

| Block | Refs | Why noisy |
|---|---|---|
| 24V input + bulk | C_BULK_24V1, C_BYPASS_24V1, C_IN_BUCK | High di/dt input ripple |
| TPS54331 buck | U3, L1, C_OUT_BUCK_1/2, C_SS1, C_EN1 | Switching node, hot loop |
| CN3704 charger | U5, L_CHG1, D_CHG_CAT1, Q_CHG1 | Switching node |
| DRV8874 ×2 | U7, U8, VM decap, PGND | Motor PWM return, high current |
| Motor connectors | J-motor outputs | Stall current return |
| Blower feed | J-blower | Up to 3.0A return |

### QUIET region (sensitive-return) — keep clustered, away from noisy region
Small-signal returns that must reference clean ground:

| Block | Refs | Why sensitive |
|---|---|---|
| ADC supply-switchover divider | R_ADC_TOP1, R_ADC_BOT1 → U1 IO8 | ADC1_CH7 reads 24V rail switchover (OSP detect); noisy GND = false trips |
| IR edge sensors | OPT1/2/3 (pin 2 E, pin 4 C), R_24/25/26 | Analog photo-current; noisy GND = false edge detection |
| IR remote receiver | TSOP38238 (per schematic) | Demodulated signal sensitive to supply/GND noise |
| Hall encoder interface | U6 level shifter, R_ENC_PU | Digital but timing-sensitive |

### NEUTRAL region — digital, moderate sensitivity
ESP32-S3 (U1) core/decoupling, USB-C (J9), LEDs, buzzer. Place between regions;
ESP32 digital ground noise is tolerable but keep its decaps tight.

## Implementation rules (single plane, no splits)

1. **L2 stays ONE solid pour. No cuts, no moats, no split islands.** (Per Group
   A — a split reintroduces return discontinuity.)
2. **Partition by component PLACEMENT**, not by copper cuts. Noisy cluster on
   one side of the board, quiet cluster on the other.
3. **Route quiet signals so their return path on L2 does NOT cross under the
   buck/motor switching regions.** Keep them physically over "their own" quiet
   area of the plane.
4. **Single connection point philosophy applies to PLACEMENT** — quiet returns
   naturally converge near the MCU ADC reference, noisy returns near the power
   input. Let geometry do the partitioning.
5. **Stitch L4 GND fill to L2 with vias** generously, especially under/around
   the switching ICs (thermal + return-path continuity).

---

# B5 — CRITICAL POWER-LOOP IDENTIFICATION (PLACE-FIRST LIST)

These loops define the floorplan. **Place and route these BEFORE anything else.**
Each is a high-di/dt loop where enclosed area = radiated EMI and ringing.
Governing rule: **minimize the physical loop area of each.**

## Place-first priority order

### 1. TPS54331 buck "hot loop" — HIGHEST PRIORITY
The fastest di/dt loop on the board. Path:
```
C_IN_BUCK (input cap +) → U3 VIN → U3 SW → L1 → C_OUT_BUCK → GND → back to C_IN_BUCK (−)
```
**Rules:**
- Input cap C_IN_BUCK as physically close to U3 VIN/GND as possible — this is
  the loop that matters most. Tight.
- SW node (U3 pin → L1): short and SMALL copper (per Group A SWITCH_NODE
  inverted rule — minimize area, do not widen).
- L1 and C_OUT close to U3.
- U3 thermal PAD (pin 7 GND region) → vias → L2/L4 GND fill directly below.
- Keep the entire loop on L1 with L2 GND directly underneath for tight return.

### 2. DRV8874 ×2 — VM decoupling + sense (per driver)
Two instances (U7, U8). High current + fast PWM edges.
```
VM decap loop:  C_VM (local bulk) → U7/U8 VM (pin 11) → PGND (pin 9) → back
Sense path:     R_SNS1 region → IPROPI (pin 6) — keep sense return clean
```
**Rules:**
- Local VM decoupling cap RIGHT at each driver's VM/PGND pins — do not share a
  far-away bulk cap for the high-frequency loop.
- Thermal PAD (pin 17) → via array → GND fill (these run hot: RDS(on) × motor
  current).
- OUT traces to motor connectors: 0.8mm top-layer (Group A MOTOR_OUT).
- Keep both drivers in the NOISY region, near motor connectors, away from quiet
  cluster.
- PGND of both drivers ties to the solid plane near the power-input return area.

### 3. CN3704 charger switch loop
```
Input → U5 (switch node) → L_CHG1 → D_CHG_CAT1 → C_OUT_CHG → GND → back
```
**Rules:**
- L_CHG1, D_CHG_CAT1, C_OUT_CHG clustered tight around U5.
- Switch node small (same inverted rule as buck SW).
- C_IN_CHG close to U5 input.
- Place in NOISY region.

### 4. ESP32-S3-WROOM-1 antenna keepout — RF, place-first as a CONSTRAINT
Not a current loop, but a hard placement constraint that competes for the same
board edge as connectors.
**Rules:**
- Module antenna end at a BOARD EDGE.
- **NO copper on ANY layer under the antenna keepout** (L1–L4 all cleared).
  This includes the L2 GND plane and L3 power — antenna zone is a full-stack
  copper exclusion.
- No traces routed under or near the antenna.
- Keep switching regulators (U3, U5) and motor drivers physically distant from
  the antenna to avoid coupling 2.4GHz desense.

## Floorplan consequence (how B4 + B5 combine)

```
┌─────────────────────────────────────────────┐
│ [ANTENNA KEEPOUT — no copper any layer]       │ ← board edge
│  ESP32-S3 (U1) ────────────────  USB-C (J9)   │
│                                                │
│  QUIET REGION          │   NOISY REGION        │
│  ADC divider           │   TPS54331 buck (1)   │
│  IR sensors OPT1-3      │   DRV8874 ×2 (2)      │
│  IR receiver           │   CN3704 charger (3)  │
│  Hall/encoder iface    │   24V input + bulk    │
│                        │   motor + blower conn │
│  (quiet returns here)  │   (power returns here)│
└─────────────────────────────────────────────┘
        ONE solid L2 GND plane underneath — no splits
        Partition is by PLACEMENT, not by copper cuts
```

---

# GROUP B — LOCKED DECISIONS SUMMARY

| # | Decision | Value |
|---|---|---|
| B4 | Grounding scheme | Single continuous L2 plane, NO splits |
| B4 | Star ground | REJECTED — wrong frequency regime, worsens EMI |
| B4 | Partition method | By component PLACEMENT, not copper cuts |
| B4 | Quiet region | ADC divider, IR sensors (OPT1-3), IR rx, encoder iface |
| B4 | Noisy region | Buck, charger, DRV8874 ×2, 24V input, motor/blower conn |
| B5 | Place-first #1 | TPS54331 hot loop (highest priority) |
| B5 | Place-first #2 | DRV8874 ×2 VM decap + sense |
| B5 | Place-first #3 | CN3704 charger switch loop |
| B5 | Place-first #4 | ESP32-S3 antenna keepout (full-stack copper exclusion) |

# OPEN FLAGS TO CARRY FORWARD

1. **C_VM local DRV8874 decap** — confirm a local bulk cap exists at each
   driver's VM pin in BOM; if shared/far, the HF loop suffers. (Verify against
   BOM — may be C_23/C_27 or similar; check placement intent.)
2. **R_SNS1 sense routing** — single shared sense or per-driver? Keep sense
   return out of high-current path. Confirm in layout.
3. **Antenna keepout vs. connector perimeter conflict** — antenna needs a board
   edge; 11 connectors also need edges. May compete for perimeter (carried from
   Group A flag #4). Resolve in placement.
4. **Encoder interface (U6) region** — listed quiet but it's digital; if timing
   is robust it can sit neutral. Confirm during placement.

# NEXT (GROUP C — Library / DFM Correctness)
- C6: Footprint assignment audit (all 114 refs) — polarized caps, thermal pads
  (AMS1117 SOT-223 back-tab, DRV8874 PAD pin 17, TPS54331 PAD), LCSC part-number
  lock on JLC-assembled parts.
- C7: JLCPCB DFM rules loaded into KiCad Board Setup as hard DRC constraints.


# ═══════════════════════════════════════════════════════
# GROUP C — LIBRARY / DATA CORRECTNESS
# ═══════════════════════════════════════════════════════

**Status:** 🟢 COMPLETE — ZERO open flags across all 4 sheets + C7 DFM rules
**Depends on:** Groups A, B
**Feeds into:** Group D (BOM, pinout, decap map)
**Includes:** C6 (footprint/type/voltage audit, all sheets) + C7 (JLCPCB DFM rules)

> Source-of-truth rule applied throughout: NETLIST wins where it disagrees with
> any Phase 4 doc. All working voltages derived from netlist pin traces.

---

# DERATING RULES (applied board-wide)

| Type | Derating | Reason |
|---|---|---|
| Ceramic MLCC (X5R/X7R) | >= 2x working V | DC-bias capacitance loss |
| Tantalum | >= 2x working V | Fails SHORT — reliability necessity |
| Electrolytic / polymer | >= 1.5x working V | Standard margin |

**Hand-solder floor:** passives 0603; ICs SOIC/SOT/TSSOP visible leads;
thermal-pad ICs (TPS54331, DRV8874 x2) assigned to JLCPCB assembly.

---

# ═══════════════════════════════════════
# SHEET 1 — PWR_Rails
# TPS54331 Buck + AMS1117 LDO + 24V Protection
# ═══════════════════════════════════════

## S1 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_BULK_24V1 | 100uF | +24V | 24V | Electrolytic polarized | 35V | Through-hole |
| C_BYPASS_24V1 | 100nF | +24V | 24V | Ceramic X7R | 50V | 0603 |
| C_IN_BUCK(IN_BYPASS)1 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805 |
| C_OUT_BUCK_1 | 47uF | +5V | 5V | Ceramic X5R | 10V (16V optional) | 0805 |
| C_OUT_BUCK_2 | 47uF | +5V | 5V | Ceramic X5R | 10V (16V optional) | 0805 |
| C_BOOT1 | 100nF | BOOT<->PH_NODE | bootstrap | Ceramic X7R | 50V | 0603 |
| C_SS1 | 10nF | SS->GND | <5V | Ceramic X7R (C0G pref) | 50V | 0603 |
| C_COMP1 | 1nF | comp net | <5V | Ceramic C0G preferred | 16V | 0603 |
| C_COMP2 | 10pF | comp->GND | <5V | Ceramic C0G MANDATORY | 16V | 0603 |
| C_IN_LDO1 | 10uF | +5V | 5V | Ceramic X5R | 50V / 16V min | 0805 |
| C_OUT_LDO_1 | 22uF | +3.3V | 3.3V | TANTALUM ONLY | 10V | Tant Case B (3528) |

> C_COMP2 (10pF): C0G mandatory — X7R unstable at this value.
> C_OUT_LDO_1: tantalum mandatory — AMS1117 requires ESR 0.5-3 ohm for loop
> stability. Ceramic substitution causes oscillation. Non-negotiable.
> C_BULK_24V1: polarized footprint, correct polarity mark required.

## S1 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| J8 | Barrel jack 5.5x2.1mm | Through-hole | DC input |
| F1 | Polyfuse Ihold 4A / 30V | 1812 SMD | Hold>=continuous, trip sane vs 6.6A peak |
| Q1 | AO4407A | SOIC-8 | P-FET reverse-polarity. Vgs=-12V (within +-20V) |
| D1 | SMBJ24A TVS | SMB (DO-214AA) | Vbr_max 29.6V vs CN3704 30V abs max (0.4V margin) |
| D2 | SS34 40V/3A | SMA (DO-214AC) | Buck catch diode. Without it PH rings ~-18.8V -> kills U3 |
| L1 | 6.8uH | SWPA6045S6R8MT — 6x6x4.5mm shielded | Isat 3A / Irms 4.3A / DCR 31mOhm. LCSC C57254 |
| U3 | TPS54331DDA | HSOP-8 exposed pad | THERMAL PAD -> GND + via stitching. JLC assembles |
| U4 | AMS1117-3.3 | SOT-223 | Back-tab = heatsink. TAB=OUT (+3.3V). Large copper pour mandatory |
| R_FB1 | 105k 1% | 0603 | Vout = 0.8*(1+105k/20k) = 4.99V |
| R_FB2 | 20k 1% | 0603 | FB divider bottom |
| R_COMP1 | 66.5k 1% | 0603 | Post-WEBENCH value (Phase 4 doc said 100k — stale) |
| R_EN_HI1 | 100k | 0603 | EN/UVLO divider top |
| R_EN_LO1 | 10k | 0603 | EN/UVLO divider bottom |
| R_Top1 | 10k | 0603 | P-FET gate divider top |
| R_Bot1 | 10k | 0603 | P-FET gate divider bottom |

## S1 — L1 INDUCTOR VERIFICATION

```
5V rail load (derived from netlist): ~0.81A
dI_L = (5*19)/(24*6.8e-6*570e3) = 1.02A ripple
I_peak = 0.81 + 0.51 = 1.32A
Isat 3.0A / 1.32A = 2.3x margin — PASS
```

Phase 4 Bourns SRR1260-150Y (15uH) is WRONG VALUE — do not carry to BOM.

## S1 — NETLIST CHANGES FROM PHASE 4
- L1: 15uH -> 6.8uH; new part SWPA6045S6R8MT (C57254)
- C_COMP: 10nF -> C_COMP1 1nF + C_COMP2 10pF (post-WEBENCH)
- R_COMP1: 100k -> 66.5k (post-WEBENCH)
- C_OUT_LDO_1: 10uF -> 22uF tantalum Case B
- D2: generic -> SS34 | U3: DR -> DDA HSOP-8

---

# ═══════════════════════════════════════
# SHEET 2 — MCU_Peripherals
# ESP32-S3 + 74LVC2T45 + USB-C + ADC sense + Switches
# ═══════════════════════════════════════

## S2 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_EN1 | 1uF | EN_RC<->GND | 3.3V | Ceramic X7R | 16V | 0603 |
| C_74LVC_A1 | 100nF | +3.3V | 3.3V | Ceramic X7R | 16V (50V from pool OK) | 0603 |
| C_74LVC_B1 | 100nF | +5V | 5V | Ceramic X7R | 16V (50V from pool OK) | 0603 |
| C_ESP_BULK1 | 10uF | +3.3V | 3.3V | Ceramic X5R | 16V | 0805 |
| C_ESP_BYPS1 | 100nF | +3.3V | 3.3V | Ceramic X7R | 16V | 0603 |

> All ceramic, non-polarized. tau = R_EN * C_EN = 10k * 1uF = 10ms (meets
> Espressif >=10ms EN hold requirement).
> C_ESP_BULK/BYPS not in Phase 4 doc — netlist additions, correctly placed.

## S2 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| U1 | ESP32-S3-WROOM-1 | Castellated 18x25.5mm | ANTENNA KEEPOUT at board edge — no copper any layer. JLC assembles. |
| U6 | 74LVC2T45DC | SOIC-8 | Level shifter B->A (5V->3.3V). DIR tied GND. |
| R_EN1 | 10k 1% | 0603 | EN pull-up |
| R_BOOT1 | 10k 1% | 0603 | GPIO0 pull-up. Holds HIGH = normal boot |
| R_STRAP1 | 10k 1% | 0603 | GPIO45 pull-down. Locks VDD_SPI=3.3V |
| R_ROM1 | 10k 1% | 0603 | GPIO46 pull-down. ROM debug disabled |
| R_ADC_TOP1 | 100k 1% | 0603 | +24V divider top. Keep >=0603 (24V across body) |
| R_ADC_BOT1 | 10k 1% | 0603 | Divider bottom. QUIET region (ADC1_CH7) |
| SW1 | SW_Boot | SMD/THT tactile | GPIO0->GND. Pull-up on node, switch to GND. Topology verified. |
| SW2 | SW_RESET | SMD/THT tactile | EN_RC_NODE->GND. |
| J9 | USB-C 2.0 16P receptacle | SMD 16P | VBUS=NC. USB_DIFF net class. D+/D- short matched pair. |
| R_CC1 | 5.1k 1% | 0603 | CC1 Rd sink ID per USB-C Table 4-25 |
| R_CC2 | 5.1k 1% | 0603 | CC2 Rd. (Phase 4 fixed from wrong 10k) |

## S2 — BOOT / RESET TOPOLOGY (verified)

```
BOOT (SW1):
  +3.3V --[ R_BOOT 10k ]--+-- GPIO0
                          |
                      [ SW1 ]
                          |
                         GND
  Press current: 3.3V/10k = 0.33mA. GPIO0 reads ~0V = download mode.

RESET (SW2):
  EN_RC_NODE --[ SW2 ]-- GND
  Press -> EN LOW -> chip reset.

Programming sequence: hold SW1, tap SW2, release SW1 -> download mode.
```

## S2 — ADC DIVIDER NOTE
V_ADC = 24 * 10k/110k = 2.18V (adapter present), 1.30V (battery-only).
Firmware threshold ~1.636V. R_ADC_TOP/BOT = QUIET region (Group B).
Firmware Phase 7: ADC_ATTEN_DB_11 required (default DB_0 saturates at 0.8V).

## S2 — NETLIST ADDITIONS BEYOND PHASE 4 DOC
- C_ESP_BULK1, C_ESP_BYPS1 (ESP32 decoupling)
- SW1 (SW_Boot), SW2 (SW_RESET) — resolves action A20
- Real Sheet 2 count: 18 parts (doc listed 14)

---

# ═══════════════════════════════════════
# SHEET 3 — Battery_Charger
# CN3704 4S Buck Charger + UPS OR-ing
# ═══════════════════════════════════════

## S3 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_IN_CHG1 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805 |
| C_VG1 | 100nF | VG<->+24V | ~8V (VG internal reg) | Ceramic X7R | 50V | 0603 |
| C_OUT_CHG1 | 10uF | BAT_OUT | 16.8V (4S CV max) | Ceramic X5R | 50V / 35V min | 0805 |
| C_COM1 | 470pF | COM1->GND | <5V | Ceramic C0G pref | 50V | 0603 |
| C_COM2 | 220nF | COM2_RC->GND | <5V | Ceramic X7R | 50V | 0603 |
| C_COM3 | 100nF | COM3->GND | <5V | Ceramic X7R | 50V | 0603 |

> All ceramic, non-polarized. C_VG: bypass between VG (pin1) and VCC (pin15)
> NOT to GND — this is a supply bypass, not a decoupling cap to ground.
> C_COM values are fixed by CN3704 datasheet p.7 — do not substitute.

## S3 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| U5 | CN3704 | TSSOP-16 | LCSC C51659. Pin1=VG (NOT VCC). Pin10=test->GND. Pin12=NC. |
| Q_CHG1 | AO3407A | SOT-23 | P-FET buck switch. Pin1=G/2=S/3=D. Vgs_on=-8V, Vds 30V. |
| D_CHG_CAT1 | SS34 40V/3A | SMA (DO-214AC) | Catch/freewheel diode (pool) |
| D_ORING1 | SS54 40V/5A | SMA (DO-214AC) | UPS OR-ing. MUST be SS54 — SS34(3A) insufficient. Anode->BAT, Cathode->+24V |
| L_CHG1 | 22uH | MWSA1004-220MT — 10.5x11.5x4.0mm | Isat 5.5A / Irms 5.0A / DCR 66mOhm. LCSC C143965. Reserve ~12x12mm in NOISY region |
| R_SNS1 | 100mOhm | 1206 | Kelvin sense. I_CH=2A. P=0.4W/0.5W=1.25x. Confirm >=0.5W when pulling part |
| R_EOC1 | 1k 1% | 0603 | I_EOC = 196mA = C/10 |
| R_NTC_BIAS1 | 10k 1% | 0603 | NTC parallel bias. Prevents floating TEMP |
| R_COM2 | 120R 1% | 0603 | COM2 comp series R |
| R_BLEED_CHG1 | 20k 1% | 0603 | VCC sleep-mode bleed (pool) |
| J7 | 3-pin JST-XH | Through-hole | BAT+/BAT-/NTC |

## S3 — L_CHG1 INDUCTOR VERIFICATION

```
Vin=24V, Vout=16.8V (4S CV), f_sw=300kHz, I_CH=2.0A
D = 16.8/24 = 0.70
dI_L = 16.8*7.2/(24*22e-6*300e3) = 0.76A (ripple ratio 38%)
I_peak = 2.0 + 0.38 = 2.38A
Isat 5.5A / 2.38A = 2.3x — PASS
Irms 5.0A / 2.0A  = 2.5x — PASS
DCR loss = 2.0^2 * 0.066 = 264mW (acceptable on 10.5x11.5mm body)
```

28uH was the ideal ripple target (30%) but no sourceable >=3A Isat part exists
in that value. 22uH at 38% ripple is within standard 20-40% range. Metal-alloy
core saturates gracefully (soft knee). Phase 4 SRR1260-4R7Y (4.7uH) is WRONG
VALUE — do not carry to BOM.

## S3 — NETLIST CHANGES FROM PHASE 4
- L_CHG1: 4.7uH -> 28uH (user) -> 22uH (reselected); part MWSA1004-220MT (C143965)
- All other values match Phase 4 Rev C

---

# ═══════════════════════════════════════
# SHEET 4 — Motor_Sensing
# DRV8874 x2 + Encoders + IR + Buzzer + LEDs
# ═══════════════════════════════════════

## S4 — CAPACITOR AUDIT

| Ref | Value | Rail | Working V | Type | Min rated V | Package |
|---|---|---|---|---|---|---|
| C_20 | 100nF | +24V | 24V | Ceramic X7R | 50V | 0603 |
| C_21 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805/1206 |
| C_24 | 100nF | +24V | 24V | Ceramic X7R | 50V | 0603 |
| C_25 | 10uF | +24V | 24V | Ceramic X5R | 50V | 0805/1206 |
| C_23 | 100nF | VCP<->+24V | bootstrap | Ceramic X7R | 50V | 0603 |
| C_27 | 100nF | VCP<->+24V | bootstrap | Ceramic X7R | 50V | 0603 |
| C_CP_A1 | 22nF | CPH<->CPL (U7) | charge-pump | Ceramic X7R | 50V | 0603 |
| C_CP_B1 | 22nF | CPH<->CPL (U8) | charge-pump | Ceramic X7R | 50V | 0603 |
| C_28 | 100nF | TSOP VS | 3.3V | Ceramic X7R | 16V | 0603 |
| C_28B1 | 10uF | TSOP VS | 3.3V | Ceramic X5R | 16V | 0805 |

> All ceramic, non-polarized. C_CP (22nF) is datasheet-mandated — no substitution.
> C_21/C_25 (10uF 24V): consider 1206 X7R for better DC-bias capacitance retention
> during motor PWM switching (optional upgrade, 50V X5R 0805 meets derating).

## S4 — NON-CAP COMPONENTS

| Ref | Part | Package | Notes |
|---|---|---|---|
| U7 | DRV8874PWPR (Motor A) | HTSSOP-16 PowerPAD | THERMAL PAD (pin17) -> GND + via array. JLC assembles. VREF=+3.3V. |
| U8 | DRV8874PWPR (Motor B) | HTSSOP-16 PowerPAD | Same thermal pad requirement. |
| U9 | TSOP38238 | 3-pin | VS via R_1 (100R) + C_28/C_28B1. 38kHz IR rx. |
| OPT1/OPT2/OPT3 | TCRT5000L | 4-lead leaded | Wire by pin number (duplicate C label hazard). LED R=1k -> 3.75mA (5-8mm range, intentional). |
| Q2 | AO3400A | SOT-23 | N-FET buzzer switch. Pin1=G/2=S/3=D. Vgs(th)max 1.45V, overdrive 1.85V. Gate: R_36 (1k series) + R_GATE_PD1 (10k->GND). |
| PIEZO1 | CPI-2316-5-85T | THT/SMD | Active piezo, ~30-40mA, low-side Q2. |
| LED_1..LED_4 | RED/ORG/GRN/BLU | 0603/0805 | Series R 180R (R_30-33) -> ~7mA |
| LED_5/LED_6 | CHG/DONE status | 0603/0805 | CN3704 open-drain driven. Series R 180R (R_34/35). |
| R_1 | 100R | 0603 | TSOP VS series RC filter |
| R_20/21/22/23 | 10k | 0603 | Encoder/signal pulls (pool) |
| R_24/25/26 | 1k | 0603 | TCRT5000L LED current (pool) |
| R_27/28/29 | 10k | 0603 | IR sensor phototransistor pull-up ->+3.3V (pool) |
| R_30..R_35 | 180R | 0603 | LED series (pool) |
| R_36 | 1k | 0603 | Q2 gate series |
| R_GATE_PD1 | 10k | 0603 | Q2 gate pull-down -> GND (pool) |
| R_ENC_PD1/PD2 | 10k | 0603 | Encoder pull-UP -> +5V (PD name is legacy, wired as pull-up) |

## S4 — DRV8874 THERMAL PAD (mandatory)
Via array from L1 exposed pad -> L2 GND plane -> L4 GND fill on both U7 and U8.
Local VM decap (C_20/C_21 for U7, C_24/C_25 for U8) must sit RIGHT at VM/PGND
pins — this is the high-di/dt loop (Group B place-first #2). Both drivers in the
NOISY region near motor connectors.

## S4 — NETLIST RECONCILIATION
No drift from Phase 4 Rev E. All values confirmed.

---

# ═══════════════════════════════════════
# BOARD-WIDE SUMMARY
# ═══════════════════════════════════════

## THERMAL-PAD PARTS (via stitching mandatory in layout)

| Ref | IC | Package | Pad connects to |
|---|---|---|---|
| U3 | TPS54331DDA | HSOP-8 exposed pad | GND |
| U4 | AMS1117-3.3 | SOT-223 back-tab | +3.3V (TAB=OUT) |
| U7 | DRV8874PWPR (A) | HTSSOP-16 PowerPAD | GND |
| U8 | DRV8874PWPR (B) | HTSSOP-16 PowerPAD | GND |

## POLARIZED PARTS (correct polarity mark mandatory)

| Ref | Type | Sheet |
|---|---|---|
| C_BULK_24V1 | Electrolytic, through-hole | Sheet 1 |
| C_OUT_LDO_1 | Tantalum Case B (3528) | Sheet 1 |

All other caps board-wide = ceramic (non-polarized).

## C0G DIELECTRIC REQUIRED

| Ref | Value | Reason |
|---|---|---|
| C_COMP2 | 10pF | **Mandatory** — X7R unstable at this value |
| C_COMP1 | 1nF | Preferred |
| C_SS1 | 10nF | Preferred |
| C_COM1 | 470pF | Preferred |

## CONFIRMED INDUCTORS (both selected + datasheet-verified)

| Ref | Value | Part | LCSC | Isat | Irms | DCR |
|---|---|---|---|---|---|---|
| L1 | 6.8uH | Sunlord SWPA6045S6R8MT | C57254 | 3.0A | 4.3A | 31mOhm |
| L_CHG1 | 22uH | Sunlord MWSA1004-220MT | C143965 | 5.5A | 5.0A | 66mOhm |

## LARGE FOOTPRINTS (budget against 85x70mm board)

| Part | Footprint size | Location |
|---|---|---|
| U1 ESP32-S3-WROOM-1 | 18x25.5mm + antenna keepout | Board edge |
| L_CHG1 MWSA1004-220MT | 10.5x11.5mm (reserve 12x12mm) | NOISY region |
| L1 SWPA6045S6R8MT | 6x6x4.5mm | NOISY region (near buck) |
| C_BULK_24V1 | Through-hole (TBD body) | Near 24V input |
| 11 connectors (J-series) | ~50mm² avg, edge-placed | Board perimeter |

## PLACEMENT INTENT (ties to Group B)

| Region | Parts |
|---|---|
| NOISY | U3 TPS54331, U5 CN3704, U7/U8 DRV8874, Q_CHG1, L1, L_CHG1, D_CHG_CAT1, D_ORING1, C_BULK_24V1, 24V decaps, motor/blower connectors |
| QUIET | OPT1-3 TCRT5000L, U9 TSOP38238, R_ADC_TOP1/BOT1, R_NTC_BIAS1 |
| NEUTRAL | U1 ESP32-S3, U6 74LVC2T45, J9 USB-C, LEDs, PIEZO1/Q2, SW1/SW2 |

## ITEMS CARRIED TO PLACEMENT / BRING-UP (not flags)

1. C_21/C_25/C_IN_BUCK DC-bias retention — optional 1206 X7R upgrade.
2. R_SNS1 1206: confirm rated >=0.5W when pulling LCSC part.
3. L_CHG1 12x12mm fit vs 85x70 board — verify in placement.
4. 5V rail load: bench-verify at bring-up (Phase 8).
5. SW node scope at first power-on (Phase 8 A9).

---

# ═══════════════════════════════════════
# C7 — JLCPCB DFM RULES (KiCad Board Setup)
# ═══════════════════════════════════════

Values for KiCad **Board Setup -> Design Rules -> Constraints / Net Classes**.
Source: JLCPCB published capabilities (verified). Process target: standard
4-layer, 1oz outer copper, 0.5oz-1oz inner, 1.6mm thickness, through-hole vias.

> **Design philosophy:** use the RECOMMENDED-for-yield floor, NOT the absolute
> minimum. JLCPCB can etch 3.5-4mil on 4-layer, but yield drops. A first-spin
> maker board should sit at 6mil/6mil and 0.3mm drill — comfortably inside the
> process so the board comes back right the first time. Tighten only where a
> specific part footprint forces it.

## C7.1 — Trace width / spacing

| Parameter | JLCPCB capability | **Set in DRC (recommended floor)** | Reason |
|---|---|---|---|
| Min trace width (4-layer, 1oz) | 3.5mil absolute / 6mil recommended | **6mil (0.152mm)** | Yield + reliability headroom |
| Min trace spacing | 3.5mil absolute / 6mil recommended | **6mil (0.152mm)** | Same |
| Min clearance (copper-copper) | — | **6mil (0.152mm)** | Matches spacing |
| Copper-to-edge clearance | 0.3mm min | **0.3mm (11.8mil)** | Board-edge keepout |

## C7.2 — Vias

| Parameter | JLCPCB capability | **Set in DRC** | Reason |
|---|---|---|---|
| Min via hole (drill) | 0.15mm (multilayer) / 0.3mm recommended | **0.3mm (0.0118")** | <0.3mm = "small hole" surcharge + lower yield |
| Min via diameter (pad) | drill + 0.3mm annular | **0.6mm (0.0236")** | 0.3mm drill + 0.15mm ring each side |
| Min annular ring | 0.13-0.15mm | **0.15mm (5.9mil)** | Drill-registration tolerance (~3mil) margin |
| Aspect ratio (thickness/drill) | <=10:1 | 1.6/0.3 = 5.3:1 OK | Plating reliability |

> Standard signal via to set as KiCad default: **0.6mm pad / 0.3mm drill.**
> Avoids the small-hole surcharge entirely.

## C7.3 — Drill / holes (through-hole parts)

| Parameter | **Set** | Reason |
|---|---|---|
| Min PTH drill | 0.3mm | Same small-hole threshold |
| Drill increment | 0.05mm | JLCPCB drill-bit steps |
| Min PTH pad | drill + 0.3mm | Annular ring both sides |

## C7.4 — Silkscreen / mask (DRC + DRC-adjacent)

| Parameter | **Set** | Reason |
|---|---|---|
| Min silkscreen text height | 1mm (0.8mm absolute) | Legibility after fab |
| Min silkscreen line width | 0.15mm | Print resolution |
| Solder mask expansion | 0.05mm (typical) | Prevents exposed copper / bridging |
| Silkscreen over pad/via | DISALLOW | Mask misregistration |

## C7.5 — CASCADE RESOLUTION: C7 floor vs Group A trace widths

The cascade flag (Task 7 floor colliding with Task 3 widths) RESOLVES cleanly —
the 6mil floor is far below every power width, so no conflict. The REAL
interaction is **via current capacity**, not trace width.

Group A widths vs the 6mil DRC floor:

| Net class (Group A) | Required width | 6mil floor | Conflict? |
|---|---|---|---|
| POWER_24V (pour) | 3.56mm if traced (pour used) | 0.152mm | No — pour |
| MOTOR_OUT | 0.8mm (top) | 0.152mm | No (5x over floor) |
| POWER_5V | 0.6mm | 0.152mm | No |
| POWER_3V3 | 0.4mm | 0.152mm | No |
| SIGNAL | 0.25mm | 0.152mm | No |

**No width collision.** Every power trace is well above the 6mil floor; signal
traces sit at 0.25mm (1.6x the floor). The DRC floor is a safety net, not a
constraint that fights the design.

### The actual cascade: VIA current capacity

Rule: one 0.3mm via, 1oz copper ~= 1A. Where a power net changes layers, a
single via is NOT enough — stitch with multiple vias:

| Net | Current | Min vias (1A each) | **Use (w/ margin)** |
|---|---|---|---|
| POWER_24V pour transition | 3.0A | 3 | **4 vias** |
| L_CHG charger path | 2.0A | 2 | **3 vias** |
| MOTOR_OUT (per branch) | 1.8A | 2 | **3 vias** |
| POWER_5V | 0.81A | 1 | **2 vias** |
| POWER_3V3 | 0.5A | 1 | **2 vias** |

**Layout rule (carry into routing):** any power-net layer transition uses a via
ARRAY per the count above, never a single via. The DRV8874 and TPS54331 thermal
pads already use via arrays for heat — those double as current vias. The 24V
pour on L3 connects to L1/L4 via stitched arrays inherently.

## C7.6 — KiCad Net-Class table (combines Group A + C7)

Set these in **Board Setup -> Net Classes**:

| Net class | Trace width | Clearance | Via size/drill | Members |
|---|---|---|---|---|
| POWER_24V | 2.0mm (stub) / pour | 0.3mm | 0.6/0.3 x4 array | +24V, VM, blower feed |
| MOTOR_OUT | 0.8mm | 0.2mm | 0.6/0.3 x3 | DRV8874 OUT->motors |
| POWER_5V | 0.6mm | 0.15mm | 0.6/0.3 x2 | +5V |
| POWER_3V3 | 0.4mm | 0.15mm | 0.6/0.3 x2 | +3.3V |
| CHARGER | 0.8mm | 0.2mm | 0.6/0.3 x3 | SW_NODE_CHG, CSP, BAT path |
| SWITCH_NODE | minimal (small) | 0.15mm | 0.6/0.3 | TPS54331 SW, CN3704 sw — KEEP SMALL |
| USB_DIFF | 0.25mm matched | 0.15mm | 0.6/0.3 | USB_DP/DN (short matched pair, no formal 90ohm) |
| DEFAULT/SIGNAL | 0.25mm | 0.15mm | 0.6/0.3 | everything else |

> Before routing: enter C7.1-C7.4 as global constraints, then this net-class
> table. Run DRC continuously, not just at the end. Run JLCPCB's free DFM tool
> on the Gerbers before ordering as a final cross-check.

---

# GROUP C — FULLY COMPLETE (C6 + C7)

All four sheets audited (C6), all parts have confirmed footprint/type/voltage,
zero open flags. DFM rules defined (C7) and reconciled against Group A widths —
no width conflict; via-current stitching rule established. Ready for layout.

# NEXT — REMAINING PHASE 5 PRE-LAYOUT

- **Group D:** Documentation pack — flat BOM with LCSC part numbers,
  connector pinout table (11 J-connectors), decap-to-IC-pin map.
- **PCB layout proper** (placement order set by Group B; constraints by C7).


# ═══════════════════════════════════════════════════════
# GROUP D — PRE-ROUTE ARTIFACTS (DOCUMENTATION PACK)
# ═══════════════════════════════════════════════════════

**Status:** 🟢 COMPLETE
**Depends on:** Groups A, B, C
**Changes no upstream decision — packages outputs for layout**
**Contents:** D8.1 Flat BOM | D8.2 Connector pinout | D8.3 Decap-to-IC-pin map

---

# D8.1 — FLAT BOM (keyed by ref designator)

## ICs / Modules / Semiconductors

| Ref | Value / Part | Package | LCSC | Notes |
|---|---|---|---|---|
| U1 | ESP32-S3-WROOM-1 | Module 18x25.5mm | TBD-pull | JLC assembles. Antenna keepout. |
| U3 | TPS54331DDA | HSOP-8 (PowerPAD) | TBD-pull | DDA variant (thermal pad). NOT DR. |
| U4 | AMS1117-3.3 | SOT-223 | C6186 | LCSC Basic. Tab=OUT. |
| U5 | CN3704 | TSSOP-16 | C51659 | Charger controller. |
| U6 | 74LVC2T45DC | SOIC-8 | TBD-pull | Level shifter. |
| U7 | DRV8874PWPR (A) | HTSSOP-16 PowerPAD | TBD-pull | JLC assembles. Thermal pad. |
| U8 | DRV8874PWPR (B) | HTSSOP-16 PowerPAD | TBD-pull | JLC assembles. Thermal pad. |
| U9 | TSOP38238 | 3-pin | TBD-pull | 38kHz IR rx. |
| Q1 | AO4407A | SOIC-8 | TBD-pull | P-FET reverse-polarity. |
| Q2 | AO3400A | SOT-23 | TBD-pull | N-FET buzzer switch. |
| Q_CHG1 | AO3407A | SOT-23 | TBD-pull | P-FET charger switch. |
| D1 | SMBJ24A (TVS) | SMB DO-214AA | TBD-pull | 24V clamp. |
| D2 | SS34 | SMA DO-214AC | TBD-pull | Buck catch diode (40V/3A). |
| D_CHG_CAT1 | SS34 | SMA DO-214AC | TBD-pull | Charger catch (pool w/ D2). |
| D_ORING1 | SS54 | SMA DO-214AC | TBD-pull | UPS OR-ing (40V/5A — MUST be SS54). |
| LED_1 | RED | 0603/0805 | TBD-pull | Status. |
| LED_2 | ORANGE | 0603/0805 | TBD-pull | Status. |
| LED_3 | GREEN | 0603/0805 | TBD-pull | Status. |
| LED_4 | BLUE | 0603/0805 | TBD-pull | Status. |
| LED_5 | RED (CHG status) | 0603/0805 | TBD-pull | CN3704 CHRG. |
| LED_6 | GREEN (DONE status) | 0603/0805 | TBD-pull | CN3704 DONE. |
| OPT1/OPT2/OPT3 | TCRT5000L | 4-lead leaded | TBD-pull | IR edge sensors x3. |
| PIEZO1 | CPI-2316-5-85T | THT/SMD | TBD-pull | Active buzzer. |

## Inductors (VERIFIED this phase)

| Ref | Value | Part | Package | LCSC | Specs |
|---|---|---|---|---|---|
| L1 | 6.8uH | Sunlord SWPA6045S6R8MT | SMD 6x6x4.5mm | C57254 | Isat 3A / Irms 4.3A / DCR 31mOhm |
| L_CHG1 | 22uH | Sunlord MWSA1004-220MT | SMD 10.5x11.5mm | C143965 | Isat 5.5A / Irms 5.0A / DCR 66mOhm |

> NOTE: netlist still shows L_CHG1=28uH — UPDATE .sch to 22uH (reselected, Sheet 3).

## Capacitors

| Ref | Value | Type | Rated V | Package | LCSC | Notes |
|---|---|---|---|---|---|---|
| C_BULK_24V1 | 100uF | Electrolytic (POLARIZED) | 35V | Through-hole | TBD-pull | 24V bulk. |
| C_BYPASS_24V1 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | 24V bypass. |
| C_IN_BUCK(IN_BYPASS)1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | Buck input. |
| C_OUT_BUCK_1 | 47uF | Ceramic X5R | 10V | 0805 | TBD-pull | Buck out. |
| C_OUT_BUCK_2 | 47uF | Ceramic X5R | 10V | 0805 | TBD-pull | Buck out (parallel). |
| C_BOOT1 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | Bootstrap. |
| C_SS1 | 10nF | Ceramic X7R (C0G pref) | 50V | 0603 | TBD-pull | Soft-start. |
| C_COMP1 | 1nF | Ceramic C0G pref | 16V | 0603 | TBD-pull | Compensation. |
| C_COMP2 | 10pF | Ceramic C0G MANDATORY | 16V | 0603 | TBD-pull | Comp HF pole. |
| C_IN_LDO1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | LDO input. |
| C_OUT_LDO_1 | 22uF | TANTALUM (POLARIZED) | 10V | Case B 3528 | TBD-pull | LDO out. ESR 0.5-3ohm mandatory. |
| C_IN_CHG1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | Charger VCC. |
| C_VG1 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | CN3704 VG bypass (VG<->VCC). |
| C_OUT_CHG1 | 10uF | Ceramic X5R | 50V | 0805 | TBD-pull | Charger output. |
| C_COM1 | 470pF | Ceramic C0G pref | 50V | 0603 | TBD-pull | Charger comp. |
| C_COM2 | 220nF | Ceramic X7R | 50V | 0603 | TBD-pull | Charger comp. |
| C_COM3 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | Charger comp. |
| C_EN1 | 1uF | Ceramic X7R | 16V | 0603 | TBD-pull | EN delay. |
| C_74LVC_A1 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | U6 VCCA bypass. |
| C_74LVC_B1 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | U6 VCCB bypass. |
| C_ESP_BULK1 | 10uF | Ceramic X5R | 16V | 0805 | TBD-pull | ESP32 bulk. |
| C_ESP_BYPS1 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | ESP32 HF bypass. |
| C_20 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U7 VM bypass. |
| C_21 | 10uF | Ceramic X5R | 50V | 0805/1206 | TBD-pull | U7 VM bulk. |
| C_24 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U8 VM bypass. |
| C_25 | 10uF | Ceramic X5R | 50V | 0805/1206 | TBD-pull | U8 VM bulk. |
| C_23 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U7 VCP reservoir. |
| C_27 | 100nF | Ceramic X7R | 50V | 0603 | TBD-pull | U8 VCP reservoir. |
| C_CP_A1 | 22nF | Ceramic X7R | 50V | 0603 | TBD-pull | U7 charge-pump fly. |
| C_CP_B1 | 22nF | Ceramic X7R | 50V | 0603 | TBD-pull | U8 charge-pump fly. |
| C_28 | 100nF | Ceramic X7R | 16V | 0603 | TBD-pull | TSOP bypass. |
| C_28B1 | 10uF | Ceramic X5R | 16V | 0805 | TBD-pull | TSOP bulk. |

## Resistors (all 0603 1% unless noted)

| Ref | Value | Package | LCSC | Notes |
|---|---|---|---|---|
| R_FB1 | 105k | 0603 | TBD-pull | Buck FB top. |
| R_FB2 | 20k | 0603 | TBD-pull | Buck FB bottom. |
| R_COMP1 | 66.5k | 0603 | TBD-pull | Buck comp. |
| R_EN_HI1 | 100k | 0603 | TBD-pull | UVLO top. |
| R_EN_LO1 | 10k | 0603 | TBD-pull | UVLO bottom. |
| R_Top1 | 10k | 0603 | TBD-pull | P-FET gate div top. |
| R_Bot1 | 10k | 0603 | TBD-pull | P-FET gate div bottom. |
| R_SNS1 | 100mOhm | 1206 | TBD-pull | Kelvin sense. Confirm >=0.5W. |
| R_EOC1 | 1k | 0603 | TBD-pull | EOC program. |
| R_NTC_BIAS1 | 10k | 0603 | TBD-pull | NTC bias. |
| R_COM2 | 120 | 0603 | TBD-pull | Charger comp series. |
| R_BLEED_CHG1 | 20k | 0603 | TBD-pull | VCC bleed. |
| R_EN1 | 10k | 0603 | TBD-pull | EN pull-up. |
| R_BOOT1 | 10k | 0603 | TBD-pull | GPIO0 pull-up. |
| R_STRAP1 | 10k | 0603 | TBD-pull | GPIO45 pull-down. |
| R_ROM1 | 10k | 0603 | TBD-pull | GPIO46 pull-down. |
| R_ADC_TOP1 | 100k | 0603 | TBD-pull | ADC div top (24V — keep >=0603). |
| R_ADC_BOT1 | 10k | 0603 | TBD-pull | ADC div bottom. |
| R_CC1 | 5.1k | 0603 | TBD-pull | USB-C CC1 Rd. |
| R_CC2 | 5.1k | 0603 | TBD-pull | USB-C CC2 Rd. |
| R_1 | 100 | 0603 | TBD-pull | TSOP VS series. |
| R_20/R_21/R_22/R_23 | 10k | 0603 | TBD-pull | Encoder/signal pulls x4. |
| R_24/R_25/R_26 | 1k | 0603 | TBD-pull | TCRT5000L LED current x3. |
| R_27/R_28/R_29 | 10k | 0603 | TBD-pull | IR sensor pull-up x3. |
| R_30..R_35 | 180 | 0603 | TBD-pull | LED series x6. |
| R_36 | 1k | 0603 | TBD-pull | Q2 gate series. |
| R_GATE_PD1 | 10k | 0603 | TBD-pull | Q2 gate pull-down. |
| R_ENC_PD1/R_ENC_PD2 | 10k | 0603 | TBD-pull | Encoder pull-UP to +5V x2. |

## Connectors / Switches / Fuse

| Ref | Part | Package | LCSC | Notes |
|---|---|---|---|---|
| J7 | 3-pin header (BAT+/-/NTC) | THT | TBD-pull | Battery + NTC. |
| J8 | Barrel jack 5.5x2.1mm | THT | TBD-pull | 24V DC input. |
| J9 | USB-C 2.0 16P receptacle | SMD | TBD-pull | Power+program. |
| J1/J13 | 3-pin JST (encoder) | THT | TBD-pull | Motor B/A encoders. |
| J10/J11 | 2-pin JST (motor out) | THT | TBD-pull | Motor A/B drive. |
| J12 | 2-pin JST (blower PWM) | THT | TBD-pull | Blower signal. |
| J15/J16/J17 | 3-pin JST (IR sensor) | THT | TBD-pull | IR edge x3. |
| SW1 | Tactile (BOOT) | SMD/THT | TBD-pull | GPIO0->GND. |
| SW2 | Tactile (RESET) | SMD/THT | TBD-pull | EN->GND. |
| F1 | Polyfuse Ihold 4A/30V | 1812 | TBD-pull | 24V input protect. |

## BOM unique-value rollup (for ordering)

| Value | Qty | Refs |
|---|---|---|
| 100nF ceramic | ~12 | bypass/decap across all sheets |
| 10uF ceramic | ~7 | bulk decap |
| 10k 0603 | ~14 | pulls/dividers |
| 180 0603 | 6 | LED series |
| 1k 0603 | 5 | LED current/gate/EOC |
| 47uF | 2 | buck output |
| (others) | 1-3 each | see per-ref above |

---

# D8.2 — CONNECTOR PINOUT TABLE (harness routing + chassis)

Traced from netlist. Feeds 3D chassis harness routing + Group A connector placement.

| Connector | Function | Pin | Net | Wire (suggested) |
|---|---|---|---|---|
| **J8** | 24V DC input (barrel) | 1 | +24V_RAW (via F1) | Red |
| | | 2 | GND | Black |
| **J7** | Battery + NTC | 1 | BAT_OUT_NODE (BAT+) | Red |
| | | 2 | GND (BAT-) | Black |
| | | 3 | NTC_NODE | White |
| **J10** | Motor A drive | 1 | MOTORA_N_NODE | — |
| | | 2 | MOTORA_P_NODE | — |
| **J11** | Motor B drive | 1 | MOTORB_N_NODE | — |
| | | 2 | MOTORB_P_NODE | — |
| **J13** | Motor A encoder | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | ENC_A_5V | Signal |
| **J1** | Motor B encoder | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | ENC_B_5V | Signal |
| **J12** | Blower PWM signal | 1 | GND | Black |
| | | 2 | PWM_BLOWER | Signal |
| **J15** | IR sensor 1 | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | IR_SENS_1 | Signal |
| **J16** | IR sensor 2 | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | IR_SENS_2 | Signal |
| **J17** | IR sensor 3 | 1 | +5V | Red |
| | | 2 | GND | Black |
| | | 3 | IR_SENS_3 | Signal |
| **J9** | USB-C 2.0 | A1/B1/S1/A12/B12 | GND + shield | — |
| | | A5 | CC1_NODE | (Rd 5.1k) |
| | | B5 | CC2_NODE | (Rd 5.1k) |
| | | A6/B6 | USB_DP | D+ (matched pair) |
| | | A7/B7 | USB_DN | D- (matched pair) |
| | | A4/B4/A9/B9 | VBUS — NC | (board powered from J8) |
| | | A8/B8 | SBU1/SBU2 — NC | — |

**Notes for chassis harness:**
- WS7040 blower: driven by external driver board; J12 carries only the PWM
  signal + GND to that board (not the blower's 24V/phase wires).
- Motor connectors J10/J11 (drive) + J13/J1 (encoders) pair up per motor —
  route each motor's 2 connectors together to its JGY370.
- 5 connectors carry +5V (J1/J13/J15/J16/J17) — these set the +5V distribution
  fan-out on the board.
- All JST connectors edge-placed (Group A connector-perimeter constraint).

---

# D8.3 — DECAP-TO-IC-PIN MAP (placement, Group B place-first)

Each decoupling/bypass cap mapped to the IC pin it serves. **Layout rule: place
each cap as close as physically possible to the listed pin, return via shortest
path to GND/reference.** Ordered by placement priority.

## U3 TPS54331 (buck) — Group B place-first #1

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_IN_BUCK | 10uF | VIN pin (hot loop input) | TIGHTEST — input hot loop |
| C_BYPASS_24V1 | 100nF | VIN HF bypass | At VIN pin |
| C_BOOT1 | 100nF | BOOT<->PH | Across BOOT-PH |
| C_OUT_BUCK_1/2 | 47uF x2 | +5V output | At L1 output / load |
| C_SS1 | 10nF | SS pin | At SS |
| C_COMP1/C_COMP2 | 1nF/10pF | COMP pin | At COMP (short) |
| C_BULK_24V1 | 100uF | 24V bus bulk | Near input, less critical distance |

## U7 / U8 DRV8874 (motor drivers) — Group B place-first #2

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_21 (U7) / C_25 (U8) | 10uF | VM bulk | TIGHT at VM/PGND (di/dt loop) |
| C_20 (U7) / C_24 (U8) | 100nF | VM HF bypass | At VM pin |
| C_23 (U7) / C_27 (U8) | 100nF | VCP reservoir | At VCP pin |
| C_CP_A1 (U7) / C_CP_B1 (U8) | 22nF | CPH<->CPL charge-pump fly | Across CPH-CPL, tight |

## U5 CN3704 (charger) — Group B place-first #3

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_IN_CHG1 | 10uF | VCC input | At VCC (pin 15) |
| C_VG1 | 100nF | VG<->VCC bypass | TIGHT at VG (pin 1), return to PGND/GND |
| C_OUT_CHG1 | 10uF | Battery output | At BAT_OUT |
| C_COM1/C_COM2/C_COM3 | 470pF/220nF/100nF | Loop comp pins 8/9/11 | At respective COM pins |

## U1 ESP32-S3

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_ESP_BULK1 | 10uF | 3V3 bulk | At module 3V3 pin |
| C_ESP_BYPS1 | 100nF | 3V3 HF bypass | TIGHT at 3V3 pin |
| C_EN1 | 1uF | EN RC delay | At EN pin |

## U6 74LVC2T45

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_74LVC_A1 | 100nF | VCCA (3.3V) | At VCCA pin |
| C_74LVC_B1 | 100nF | VCCB (5V) | At VCCB pin |

## U4 AMS1117

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_IN_LDO1 | 10uF | IN (5V) | At IN pin |
| C_OUT_LDO_1 | 22uF tant | OUT (3.3V) | At OUT pin — tantalum for stability |

## U9 TSOP38238

| Cap | Value | Serves | Placement |
|---|---|---|---|
| C_28 | 100nF | VS (with R_1 RC filter) | At VS pin |
| C_28B1 | 10uF | VS bulk | At VS pin |

---

# GROUP D — COMPLETE

All three artifacts produced:
- D8.1 Flat BOM (114 parts, keyed by ref, LCSC verified where known / TBD-pull else)
- D8.2 Connector pinout (11 connectors, netlist-traced, harness-ready)
- D8.3 Decap-to-IC-pin map (placement priority per Group B)

# PHASE 5 PRE-LAYOUT — COMPLETE (Groups A/B/C/D all done)

| Group | Deliverable | Status |
|---|---|---|
| A | Envelope (85x70, 4-layer stackup, net classes/widths) | DONE |
| B | Electrical integrity (single GND plane partition, place-first loops) | DONE |
| C | Library/data (4-sheet audit + JLCPCB DFM rules) | DONE |
| D | Doc pack (BOM, pinout, decap map) | DONE |

# BEFORE LAYOUT — final to-do (carried items, not blockers)
1. Pull LCSC C-numbers for all TBD-pull parts on LCSC site.
2. Update .sch: L_CHG1 28uH -> 22uH (MWSA1004-220MT).
3. Confirm R_SNS1 1206 >=0.5W rating.
4. Lock board outline + connector XY from finished Fusion chassis.
5. Enter C7 DRC constraints + net classes into KiCad Board Setup.

# THEN -> PCB LAYOUT PROPER
Placement order: Group B place-first loops (buck -> motor drivers -> charger ->
antenna keepout), then connectors (perimeter), then signal. Route per C7 net
classes. DRC continuously. JLCPCB DFM check on Gerbers before order.

