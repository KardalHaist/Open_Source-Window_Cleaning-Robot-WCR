# Open-Source Window Cleaning Robot
## Project Gameplan & Scope Lock

**Project:** Open-Source 3D-Printable Window Cleaning Robot
**Reference Unit:** Chovery CL-1 (Model MW20230509)
**Author:** Florida Tech EE Student
**Status:** 🟢 SCOPE LOCKED — Use as guardrail for every future step
**Document Purpose:** Define the project mission, scope boundaries, and step-by-step workflow so future AI assistance stays focused and doesn't over-engineer.

---

# PART 1 — PROJECT MISSION & CONSTRAINTS

## 1.1 Primary Mission Statement

> **Build a working clone of the Chovery CL-1 window cleaning robot that can be assembled by any maker using only:**
> 1. **One custom PCB** (ordered from JLCPCB)
> 2. **3D-printed chassis parts** (printable on a consumer FDM printer)
> 3. **Off-the-shelf motors, sensors, and battery** (AliExpress / Amazon)
>
> The end deliverable is a **plug-and-play open-source product**, not a research-grade engineering platform.

## 1.2 Success Criteria — How We Know We're Done

| Criterion | Test |
|---|---|
| Sticks to window | Holds itself on a vertical glass surface with no human assist for ≥30 seconds |
| Drives | Both motors turn in commanded direction at commanded speed |
| Cleans | Pads rotate against cloth on glass, leaving visible cleaning track |
| Detects edge | Stops at window edge using IR sensors |
| Responds to remote | NEC IR remote triggers documented functions |
| Open-source | Anyone with $200 and a 3D printer can build it from the repo |

**That's it.** No autonomy beyond edge detection. No app. No fancy modes. No telemetry. Make it stick, drive, and clean.

## 1.3 Scope Boundaries — What This Project Is NOT

❌ A research platform for testing motor control algorithms
❌ A commercial product needing UL/FCC certification
❌ A mil-spec or industrial-environment device
❌ A platform with future expansion headers, debug breakouts, telemetry interfaces
❌ A mobile-app-controlled smart home device
❌ A perfect copy of the Chovery — improvements are welcome but optional

If a feature isn't in the **Chovery CL-1 reference unit**, it does not belong in V1.

## 1.4 The Reference Unit Is The Spec

The Chovery has **~40 components on its main PCB** and it works. If a component or feature is not present on the HD-MST-V2.3 reference board, we need a **specific, verifiable reason** to add it. "Theoretical edge case prevention" is not a reason. "Compliance with worst-case industrial environment" is not a reason. "The 24V rail might spike" is not a reason unless we can measure that spike.

**Default answer when adding a part: "Does the Chovery have one? No? Then we don't either, unless we can name a specific failure mode that has actually occurred."**

---

# PART 2 — ANTI-OVERREACH GUARDRAILS

## 2.1 The Three Rules (Read Before Every AI Session)

These rules exist because the project has already been over-engineered once — pushing the BOM from ~40 parts to ~100 parts across 4 audit rounds. Each rule below directly counters a specific failure mode.

### RULE 1: Match Reference Complexity ±20%

> If the Chovery CL-1 reference PCB has 40 components, our PCB should have between **32 and 48 components**. If the AI suggests a design with significantly more, **stop and ask why**.

**Why:** The reference unit works. It is field-proven. Doubling the component count to "fix" problems that don't exist creates more failure modes than it prevents.

### RULE 2: One Audit Round Per Phase, Maximum

> Each design phase gets **exactly one** AI audit pass. After that audit:
> - Fix what's flagged as **CRITICAL** (will prevent operation or destroy parts)
> - Fix what's flagged as **HIGH** if the fix is a single component swap or single resistor change
> - Document everything flagged as **MEDIUM** or **LOW** in a "future improvements" list, but **do not change the design**
>
> Then move to the next phase. **Do not re-audit the same phase with a different model.**

**Why:** Audit-on-audit-on-audit creates compounding complexity. Each audit round wants to justify its existence by finding bugs, even if those bugs are theoretical. The first audit catches the real issues. The third audit invents problems.

### RULE 3: If The AI Adds A Component, Challenge It

> Before accepting any new component added to the BOM, ask:
> 1. **"What specific failure occurs in V1 without this part?"** — must be a concrete, measurable failure, not "could theoretically..."
> 2. **"Is this part on the reference unit's PCB?"** — if no, additional justification required
> 3. **"What is the simplest single-component fix for the actual symptom?"** — often the answer is "don't add the part, just fix the value of an existing part"

If the AI cannot answer #1 without using the word "could," **don't add the part**.

## 2.2 What's In And What's Out — Component-Level Lock

This is the V1 scope. Any change to this list requires explicit user decision, not AI suggestion.

### IN — V1 Has These Functional Blocks

| Block | Components (approximate) | Reason |
|---|---|---|
| 24V input + simple reverse polarity protection | Barrel jack, fuse, 1 P-FET, 1 TVS, bulk caps | On reference unit |
| 5V buck converter | 1 IC + L + 2 caps + 2 FB resistors | On reference unit |
| 3.3V regulator (LDO is fine) | AMS1117 + 2 caps | On reference unit. Add copper pour, done. |
| Battery charging (basic) | 1 charger IC, NTC bias resistor | On reference unit |
| 2× motor drivers (24V-rated) | DRV8874 (or equivalent), VM caps, FAULT pull-ups | Reference uses these; the original TB6612 was undersized at 24V |
| 1× blower MOSFET | 1 FET, gate resistor, flyback diode | On reference unit |
| ESP32-S3 MCU | Module + EN cap + decouple + USB-C | Modern replacement for whatever MCU original uses |
| 2× Hall encoder inputs | 1 level shifter IC, pull-ups | On reference unit |
| 3× IR edge sensors | TCRT5000L + biasing resistors | On reference unit |
| 1× IR remote receiver | TSOP38238 | On reference unit |
| 4× status LEDs | 4 LEDs + 4 resistors | On reference unit |
| 1× piezo buzzer | NPN + base R + piezo | On reference unit |
| Connectors | ~10 JST-XH connectors | Match reference unit |

**Target total:** ~40–50 components. Same as reference.

### OUT — V1 Does NOT Have These

| Block | Why It's Cut |
|---|---|
| LTC4368 OVP controller + support | Reference unit doesn't have one; a simple TVS clamp is fine |
| SI4435ADY P-FET upgrade | A standard reverse-polarity P-FET in correct voltage class is fine |
| MP1471 3.3V switcher | AMS1117 with copper pour works; switcher adds complexity |
| BMS protection IC (BQ29700/BQ77904) | Battery pack has internal BMS — verify, don't add external one |
| ~~SK510L OR-ing diode for UPS~~ | ~~If battery is wired correctly to charger, charger handles it~~ — **REVERSED 2026-05-19:** This decision assumed an integrated power-path charger (BQ25713-class). After CN3704 swap, charger has NO internal power-path. **OR-ing Schottky diode (SS34) IS required for any UPS behavior.** See BOM Group 5 D_ORING. |
| BMP280 pressure sensor | Cut from reference design; safety rope is the backup |
| ~~BZX84C26 secondary clamp at BQ25713 VBUS~~ | ~~If TVS clamp on 24V rail is correct, BQ25713 is protected~~ — **UPDATED 2026-05-19:** BQ25713 swapped for CN3704. CN3704 Vin abs max = 30V; SMBJ24A clamps at ≤ 29.6V — within rating, no secondary clamp needed. |
| External 2.4 GHz antenna (Molex pigtail) | Use ESP32-S3-WROOM-1 (non-U) with onboard antenna; PETG attenuation is acceptable |
| ~~Per-pin BQ25713 cap breakdown to 7 different values~~ | ~~Generic decoupling per datasheet reference design is fine~~ — **N/A 2026-05-19:** BQ25713 removed. CN3704 needs only Cin + Cout (both 10 µF, same value). |
| DRV8874 VREF/IMODE/PMODE precision biasing | Default biasing per datasheet typical app circuit |
| 74LVC2T45 consolidation, OE/DIR precision pulls | Use level shifter per datasheet default config |
| Star-ground formal partitioning | Standard ground pour with thoughtful placement is fine |
| Polyfuse derating to 50°C ambient | Standard ambient is fine for V1 |

## 2.3 Acceptable Reasons To Deviate From The Reference

There ARE legitimate reasons to add or change components vs. the reference:

✅ **Original component is obsolete or unobtainable** (e.g., specific Chinese chip with no datasheet)
✅ **Original component voltage rating is wrong** (e.g., TB6612FNG is 15V, we need 24V → DRV8874)
✅ **Original component is hand-solder hostile** and we need JLCPCB to assemble it (e.g., specific BGA replaced with QFN)
✅ **User-specific requirement** (e.g., "I want WiFi remote control" → ESP32 instead of bare MCU)

❌ **NOT legitimate:** "Future-proofing," "industrial robustness," "what if a transient...", "best practice for high-reliability designs"

---

# PART 3 — STEP-BY-STEP GAMEPLAN

Each phase produces ONE markdown file. Each phase has exactly ONE audit. Then we move on.

## Phase Overview

```
✅ Phase 0: Reverse Engineering              [DONE — WCR_Reverse_Engineering.md]
✅ Phase 1: Project Scope & Gameplan          [DONE — this document]
🔵 Phase 2: Major Component Selection         [NEXT]
⬜ Phase 3: Minor Component & Passive BOM
⬜ Phase 4: Schematic Capture in KiCad
⬜ Phase 5: PCB Layout in KiCad
⬜ Phase 6: PCB Fab & Assembly Order (JLCPCB)
⬜ Phase 7: Firmware MVP
⬜ Phase 8: Bench Bring-Up & Validation
⬜ Phase 9: 3D Chassis Design (Fusion 360)
⬜ Phase 10: 3D Print & Mechanical Assembly
⬜ Phase 11: Full System Integration Test
✅ END — Working V1 WCR
```

---

## Phase 2 — Major Component Selection 🔵 NEXT

**Goal:** Pick the ~10 major ICs and modules. No passives yet, no part numbers for caps/resistors yet.

**Deliverable:** `WCR_Phase2_MajorComponents.md`

**What's in this phase:**
- MCU (ESP32-S3-WROOM-1 — non-U variant, onboard antenna)
- Motor driver (DRV8874 or equivalent 24V/2.5A driver)
- Buck converter (TPS54331 or equivalent 24V→5V)
- 3.3V LDO (AMS1117)
- Battery charger (**CN3704** — 4S Li-Ion buck charger, hardware-configured, fixed 16.8V CV, NTC support. Selected 2026-05-19 after BQ25713 was determined to be architecturally over-spec'd for the Chovery-clone use case.)
- Hall sensor (AH3144E or equivalent)
- Edge sensor (TCRT5000L)
- IR remote receiver (TSOP38238)
- Level shifter (74LVC2T45)
- Blower MOSFET (logic-level N-FET, 30V, 2A+)
- Drive motors (JGB37-520 or whatever matches Chovery RK-3042SAPC torque/RPM)
- Blower fan (DF-5015 family centrifugal, 24V)
- Battery (14.8V 4S LiPo with internal BMS — confirm from supplier)

**Audit checklist for Phase 2 (single pass):**
- [ ] All ICs are in JLCPCB Basic or Extended library (check directly)
- [ ] All voltage ratings ≥24V where they see 24V
- [ ] All current ratings ≥ expected peak with at least 1.5× headroom
- [ ] Each part has a verified datasheet link
- [ ] Count: should be roughly 10-12 major items, not 20+

**Phase 2 Exit Criteria:** Each row of the BOM has a part number, package, voltage rating, current rating, and datasheet link. Nothing more.

---

## Phase 3 — Minor Components & Full BOM

**Goal:** Fill in every passive (resistors, caps, inductors, connectors, LEDs). Lock the full BOM.

**Deliverable:** `WCR_Phase3_FullBOM.md`

**What's in this phase:**
- Decoupling caps for each IC (per datasheet typical app circuit — not custom-engineered)
- Feedback dividers for the buck converter
- Pull-ups for I²C, FAULT pins, nSLEEP
- LED current-limit resistors
- Connector list (JST-XH per the connector map J1–J10 in reverse engineering doc)
- Bulk caps on 24V rail and 5V rail (one each, standard values)

**Hard limits for Phase 3:**
- **Target total BOM line items: 40–50**. If we hit 60+, something is wrong.
- Each passive must trace to a specific IC datasheet's reference circuit, not custom calculation
- Default to "what the datasheet typical app circuit says" — don't optimize

**Audit checklist for Phase 3 (single pass):**
- [ ] Every IC has the decoupling specified in its datasheet (no more, no less)
- [ ] Every connector matches the reverse-engineering connector map
- [ ] Every resistor and cap has a standard E12 value
- [ ] No "what if" components — only "the datasheet requires this" components
- [ ] BOM line item count is 40–50

---

## Phase 4 — Schematic Capture (KiCad)

**Goal:** Draw the circuit in KiCad. Pass ERC. Export PDF for review.

**Deliverable:** `WCR_Phase4_Schematic.pdf` + KiCad project files

**Workflow:**
1. Create KiCad project: "WCR_V1"
2. One sheet per functional block (power, MCU, motors, sensors)
3. Place components, draw nets, label everything
4. Run ERC (Electrical Rule Check) — must pass with zero errors
5. Export PDF of schematic for review

**Audit for Phase 4:**
- KiCad ERC must pass clean (this is automated, no AI needed)
- One AI review pass: "look at the schematic PDF and verify each net matches the BOM intent"
- That's it. No "are the decoupling caps optimally placed" review.

**Phase 4 Exit:** Clean ERC + AI sanity check that the schematic captures the BOM correctly.

---

## Phase 5 — PCB Layout (KiCad)

**Goal:** Place components on the PCB. Route traces. Pass DRC.

**Deliverable:** `WCR_Phase5_Layout.pdf` + KiCad PCB file + Gerbers ready for fab

**Workflow:**
1. Set board outline (target ≤100×80 mm)
2. Place components, group by function (power on one side, MCU+sensors on other)
3. Route 24V traces wider (≥40 mil), signal traces normal (10 mil)
4. Ground pour both layers, stitch with vias
5. Run DRC — must pass
6. Generate Gerbers for JLCPCB

**Layout rules (the important ones, not all of them):**
- 24V traces ≥40 mil width
- Place buck inductor close to TPS54331 SW pin
- Thermal pads under DRV8874 (≥4 vias to ground plane)
- USB diff pair (D+/D−) length-matched
- Keep MCU away from motor switching nodes
- Mount holes match 3D printed chassis

**Audit for Phase 5:**
- KiCad DRC clean (automated)
- One AI review pass: "verify trace widths, ground pours, and critical placements"
- Done.

---

## Phase 6 — Fabrication & Assembly Order (JLCPCB)

**Goal:** Order 5 assembled PCBs from JLCPCB.

**Deliverable:** `WCR_Phase6_OrderRecord.md` (order numbers, costs, tracking)

**Workflow:**
1. Upload Gerbers to JLCPCB
2. Order PCBs (2-layer, ENIG finish, $2 + assembly)
3. Order PCBA — upload BOM CSV and CPL (centroid/pick-and-place) file
4. Confirm assembled samples for each unique part
5. Pay (~$150–200 for 5 boards assembled)
6. Wait 5–7 business days
7. Receive boards

**Audit for Phase 6:**
- Pre-order: AI reviews the JLCPCB BOM CSV for parts not in their library
- Post-receipt: visual inspection of received boards before powering up

---

## Phase 7 — Firmware MVP

**Goal:** Write the minimum firmware to make the robot work. ESP-IDF or Arduino.

**Deliverable:** Firmware repo on GitHub + flashed onto board

**Functional requirements (V1 only):**
- ~~Initialize I²C, read BQ25713 status, read battery~~ — **UPDATED 2026-05-19:** No I²C charger. Firmware reads battery voltage via ESP32 ADC on resistor divider from +24V rail (freed GPIO from former I²C bus). Charge status indicated by CN3704 hardware status pins → status LEDs.
- Read IR remote → decode NEC protocol
- Drive 2 motors with PWM + DIR per remote input
- Turn blower on at boot (or on remote command)
- Read 3 edge sensors → stop motors if edge detected
- Drive 4 LEDs per status table from reverse engineering doc
- Drive buzzer for status alerts

**NOT in V1 firmware:**
- WiFi
- App control
- Telemetry
- OTA updates
- Auto cleaning patterns (manual remote control only)

**Audit for Phase 7:** Code review for the motor PWM ISR and edge sensor interrupt — that's it.

---

## Phase 8 — Bench Bring-Up

**Goal:** Power up the assembled board on a bench (no chassis yet). Verify each function.

**Deliverable:** `WCR_Phase8_BringUp.md` (test results)

**Test sequence (in order — do NOT skip ahead):**
1. Visual inspection — solder bridges, missing parts, wrong orientation
2. Power on with 24V current-limited bench supply (set limit to 500 mA initially)
3. Measure 5V rail — should be 5.0V ±5%
4. Measure 3.3V rail — should be 3.3V ±5%
5. ESP32 should boot — verify by USB-C connection and serial output
6. Flash firmware via USB-C
7. Test motor outputs with multimeter (no motor connected yet)
8. Connect one motor, command forward at 25% PWM — should spin
9. Test all 4 LEDs
10. Test buzzer
11. Test IR remote — verify decode in serial monitor
12. Connect edge sensors — verify ADC reads change when reflective surface present
13. Connect blower — verify it spins on command
14. Connect both motors — verify both spin in commanded direction
15. Connect battery — verify charging current and charge LED behavior

**If any step fails, debug at that step. Do NOT proceed.**

**Phase 8 Exit:** All 15 steps pass.

---

## Phase 9 — 3D Chassis Design (Fusion 360)

**Goal:** Design printable chassis around the now-known-good PCB and motors.

**Deliverable:** Fusion 360 file + STEP export + STL for printing

**Design priorities (in order):**
1. PCB mounting (4 standoffs, screw-retained)
2. 2× drive motor mounts (correct shaft height vs glass surface)
3. Blower mount + intake/exhaust ducts (NO leaks — every leak is suction lost)
4. 2× pad bearing housings (608ZZ press-fit)
5. 3× edge sensor housings (recessed 3–5 mm from glass)
6. Battery compartment
7. Top shell with USB-C access cutout
8. Safety rope anchor (structural — 150 kgf rated)

**Design constraints:**
- Print on 220×220mm consumer FDM bed (Prusa MK3, Ender 3, etc.)
- Max single-part dimension: 200 mm
- Use PETG (UV-resistant, dimensionally stable, decent on glass)
- Wall thickness: 3 mm structural, 1.5 mm cosmetic
- Print orientation must avoid support material on suction-sealing surfaces

**Workflow:**
1. Import PCB STEP file from KiCad
2. Build chassis around the PCB
3. Add motor mounts referencing the JGB37-520 datasheet dimensions
4. Add pad assembly bearing housings
5. Add suction ducting (this is the hardest part — leaks kill performance)
6. Print test fits of bearings and motor mounts FIRST (don't print the whole chassis on first try)
7. Iterate

**Audit for Phase 9:**
- Print critical interfaces (motor mount, bearing housing) as test pieces first
- AI review of overall design for clearances and printability
- Verify PCB fits before committing to full chassis print

---

## Phase 10 — 3D Print & Mechanical Assembly

**Goal:** Print the chassis, assemble everything, mechanical-only function check.

**Deliverable:** Assembled robot, no power applied yet.

**Workflow:**
1. Print all chassis parts (PETG, 50% infill, 0.2 mm layers, supports as needed)
2. Press-fit bearings into pad housings
3. Mount drive motors
4. Mount blower
5. Mount PCB
6. Wire harnesses (motor power, Hall encoders, edge sensors)
7. Install battery
8. Manual test: spin pads by hand — should rotate freely with no binding
9. Manual test: pull on safety rope anchor — should not deform chassis

---

## Phase 11 — Full System Integration Test

**Goal:** Robot sticks to a window and cleans it.

**Deliverable:** Video of working robot + `WCR_Phase11_TestReport.md`

**Test sequence:**
1. Robot on bench, upside down: verify motors and blower run with remote commands
2. Robot on horizontal glass (e.g., a flat window laid on the floor): verify suction holds and pads rotate
3. Robot on slightly tilted glass (30°): verify it doesn't slide
4. Robot on vertical glass: short test with safety rope tied to fixed point
5. Full window cleaning test: vertical glass, manual remote control, monitor for 5 minutes

**Pass criteria:**
- Holds suction on vertical glass for ≥30 seconds
- Both pads rotate when commanded
- Edge sensors stop motors at window edge
- Remote control responds correctly
- No smoke, no burning smell, no LED error codes

**If pass:** 🎉 V1 done. Document, photograph, post to GitHub.

**If fail:** Diagnose, don't redesign. Single-component fixes only.

---

# PART 4 — WORKFLOW DISCIPLINE

## 4.1 Per-Phase Workflow Template

For every phase from here forward:

```
┌─────────────────────────────────────────────────┐
│  PHASE X WORKFLOW                               │
├─────────────────────────────────────────────────┤
│  1. Read this gameplan document first           │
│  2. Read the previous phase's output            │
│  3. Read the Anti-Overreach Guardrails (§2)     │
│  4. Do the work for THIS phase only             │
│  5. Run ONE AI audit pass                       │
│  6. Apply CRITICAL fixes only                   │
│  7. Document HIGH/MEDIUM fixes for "later"      │
│  8. Save the .md file                           │
│  9. Move to next phase                          │
└─────────────────────────────────────────────────┘
```

## 4.2 Anti-Patterns To Avoid

Past mistakes that cost time:

| Anti-Pattern | What It Looks Like | What To Do Instead |
|---|---|---|
| Audit-on-audit-on-audit | "Let's have Opus review what Sonnet did" | One audit per phase, done |
| Theoretical edge case prevention | "What if the 24V spikes to 40V from the wall adapter?" | Has it happened? No? Move on. |
| Component proliferation | Single bug → 5 new components added | Single bug → single fix |
| Scope creep from "while we're at it" | "Since we have I²C, let's add a pressure sensor" | If it's not in reference, no |
| Justifying audit existence | "I found 18 new bugs!" → most are theoretical | Trust the original design |

## 4.3 The "Is This Necessary?" Checklist

Before adding any component or feature, the answer must be **yes** to at least one:

- [ ] Is this present on the Chovery CL-1 reference PCB?
- [ ] Is the original component obsolete and we need a direct replacement?
- [ ] Has this specific failure mode been observed and measured?
- [ ] Does removing this make the design non-functional, not just "less robust"?

If all four are **no**, **don't add it**.

## 4.4 AI Session Opening Statement

When starting any new AI session for this project, paste the following as the first message:

```
We are working on the Open-Source WCR project. The current phase is [X].
Before doing anything, read WCR_Project_Gameplan.md, especially Part 2
(Anti-Overreach Guardrails) and the phase-specific section.

Rules:
1. Match reference unit complexity (~40 components total)
2. One audit pass per phase, no more
3. Default to "what does the reference unit do" — don't reinvent
4. If you suggest a new component, justify with a real failure mode

Do not start work until you confirm you've read the gameplan.
```

---

# PART 5 — DECISION LOG

This is where we log major decisions so future sessions know the context.

| Date | Decision | Reason |
|---|---|---|
| 2026-05-14 | Project reset after AuditRev2 over-engineering | BOM ballooned from ~40 to ~100 parts; reset to reference unit complexity |
| 2026-05-14 | Lock scope at "match Chovery CL-1 functionality" | V1 must be deliverable, not perfect |
| 2026-05-14 | Cut LTC4368, MP1471, BMS IC, BMP280, external antenna | Not on reference unit; basic equivalents work fine |
| 2026-05-14 | One AI audit per phase | Compounding audits create complexity, not safety |

---

# PART 6 — SUCCESS METRICS

**End-of-project success looks like:**

✅ GitHub repo with: PCB Gerbers, KiCad project, BOM CSV, firmware, STL files, build instructions
✅ A maker can order parts for ~$80 total and build it in a weekend
✅ It cleans a real window without falling off
✅ The BOM is ≤50 line items
✅ The build instructions fit on 2 pages

**End-of-project failure looks like:**

❌ A 100-part BOM with $400/unit cost
❌ Documentation requires an EE degree to read
❌ It works "only sometimes" or needs tweaking per build
❌ Anyone trying to build it from the repo gets stuck

---

# PART 7 — HOW TO USE AI EFFECTIVELY ON THIS PROJECT

These tips were written after experiencing what happens when AI is used without guardrails on this exact project. Read them before every session.

---

## 7.1 You Are The Engineer, AI Is The Tool

The biggest mistake on this project was letting AI make design decisions. AI should present options with tradeoffs — you choose. Any time the AI says "I recommend X" on a design decision, push back and ask:

> "What are the other options and what does each one cost me?"

Never let the AI pick unilaterally. It will always pick the most technically thorough option, which is rarely the right one for a V1 project.

---

## 7.2 Constrain Before You Start, Not After

Overengineering happens when you give AI an open-ended task with no scope limits. The AI will fill whatever space you give it. If you give it unlimited space, it produces 100 parts.

**Bad prompt:** "Design the power section."

**Good prompt:** "Design the power section. Max 8 components. Match the reference unit. Don't add anything the Chovery doesn't have."

Front-load the constraints every single time.

---

## 7.3 Ask For Options At The Right Level Of Detail

AI can go wide or deep — tell it which you want.

- **Wide (use for decisions):** "Give me 3 motor driver options with a one-line tradeoff each."
- **Deep (use when stuck):** "Deep dive on the DRV8874 IPROPI pin specifically."

If you don't specify, AI goes deep by default because it feels thorough. For most tasks you want wide first, then deep on one specific thing.

---

## 7.4 State Your Knowledge Level On The Specific Topic

"I'm an EE student" is helpful but not specific enough. Be precise per topic:

> "I understand MOSFETs conceptually but have never biased one in a real circuit."

That gets you a much better answer than either "explain MOSFETs" or assuming you know everything. Do this for each new topic — don't assume the AI remembers what you said about your background three sessions ago.

---

## 7.5 When AI Gives You A Wall Of Text, Ask For The Short Version

If you get a 40-line answer and needed 5 lines, say:

> "Summarize that in 3 bullet points."

You can always ask it to expand one specific point after. Don't read walls of text trying to find the answer — ask for the answer at the right size.

---

## 7.6 Use AI For Tedious Work, Not Judgment Calls

**AI is genuinely good at:**
- Looking up datasheet values and checking they match your requirements
- Writing boilerplate code you then modify
- Checking your math
- Generating first-draft tables and documents
- Explaining one concept multiple ways until one clicks

**AI is risky for:**
- Final design decisions (see 7.1)
- Anything where being wrong has physical consequences — always verify critical specs against the actual datasheet yourself
- Cost and availability estimates — always check JLCPCB and DigiKey directly

---

## 7.7 One Session, One Deliverable

Before opening a chat, know exactly what the output is. Not "let's work on the BOM" — but:

> "The output of this session is a completed Phase 3 BOM .md file with 40–50 line items."

Sessions without a defined output drift. Define the output first, then start.

---

## 7.8 Save Outputs Immediately

AI cannot access previous chats. The .md files you download are your entire project memory. If you lose them, that work is gone. After every session that produces a deliverable — download it, name it correctly, store it. Treat each file like a lab notebook page.

---

## 7.9 Describe Physical Symptoms, Not Theories

Especially during Phase 8 bring-up. Don't say:

> "I think the gate drive might be insufficient."

Say:

> "Motor doesn't spin. I measured 3.1V at the DRV8874 output pin, 24V at VM, PWM signal looks correct on the oscilloscope."

Physical observations get you to the answer in one exchange. Theory discussions circle for 20 messages.

---

## 7.10 This Project Is Achievable

You have a working reference unit to copy, a clear gameplan, and enough EE background to verify what AI produces. The failure mode that kills projects like this is scope creep and perfectionism — both now explicitly guarded against in this document.

The Chovery works. You are not inventing anything new. You are reverse-engineering a known-good design onto modern accessible components. Stay in the gameplan. Ship V1.

---

## 7.11 The Enforcement Prompt — Paste This If Things Go Wrong

If at any point in a session the AI is overengineering, going off-scope, adding unnecessary components, running multiple audit rounds, or producing walls of text you didn't ask for — paste this verbatim:

```
STOP. Read WCR_Project_Gameplan.md Part 2 (Anti-Overreach Guardrails) and Part 7 (How To Use AI Effectively).

You are violating one or more of the following:
- Adding components not on the reference unit without a verified failure mode
- Running more than one audit pass on the same phase
- Going deep on a topic I asked for wide
- Producing more output than the deliverable requires
- Making design decisions instead of presenting options

Reset to the current phase scope. The deliverable for this session is [INSERT DELIVERABLE].
Tell me: what is the single next action to complete that deliverable?
```

This prompt does three things: stops the current trajectory, reminds the AI of the guardrails, and forces it to re-anchor to the specific deliverable. Use it without hesitation — it is faster than trying to redirect gradually.

---

## 7.12 Warning Signs That A Session Is Going Off The Rails

If you see any of these, stop and use the Enforcement Prompt:

| Warning Sign | What It Means |
|---|---|
| AI suggests adding a component "just in case" | Scope creep starting |
| AI says "while we're at it, let's also..." | Scope creep confirmed |
| AI runs a second audit on something already audited | Compounding complexity |
| The BOM line count jumps by more than 5 in one session | Overengineering in progress |
| AI produces a calculation for a problem you haven't observed | Theoretical edge case prevention |
| Response is longer than what you asked for | Ask for the short version (Tip 7.5) |
| AI says "for a production-grade design you should..." | Remind it: this is V1, not production |
| You feel lost or don't know where you are in the project | Re-read the Phase Overview in Part 3 |

---

*Document: WCR_Project_Gameplan.md*
*Status: Locked — re-read before every working session*
*Next Phase: Phase 2 — Major Component Selection*
