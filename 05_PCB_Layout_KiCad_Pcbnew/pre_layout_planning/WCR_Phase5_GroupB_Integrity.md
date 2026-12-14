# WCR V1 — Phase 5 Pre-Layout
## GROUP B: Electrical Integrity Strategy

**Project:** Open-Source Window Cleaning Robot (WCR V1)
**Phase:** 5 — PCB Layout (Pre-Layout Planning)
**Group:** B of D — Electrical Integrity Strategy
**Status:** 🟢 LOCKED — reference during KiCad PCB layout
**Depends on:** Group A (L2 solid GND plane locked)
**Feeds into:** Floorplan / placement order in actual layout

> Group B defines how current flows and returns within the envelope Group A
> set. The grounding decision (B4) dictates WHERE the B5 loops can physically
> sit — together they become the literal placement order.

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

*Document: WCR_Phase5_GroupB_Integrity.md — combine with A/C/D deliverables at phase end.*
