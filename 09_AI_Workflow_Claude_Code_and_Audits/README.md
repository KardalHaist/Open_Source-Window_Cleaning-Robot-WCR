# 09 — AI Workflow: Claude Code, Phase Gates & Audits

[← 08 Mechanical](../08_Mechanical_Fusion360_and_3D_Prints/README.md) · [Main README](../README.md) · Next: [10 — Why Archived →](../10_Why_Archived/README.md)

I did a large part of the engineering work **with Claude**, mainly Claude Code and Claude Opus for audits. I didn't just ask it for designs. I built a **staged project system**: every phase produces one Markdown deliverable, every phase gets a structured audit, and a scope-lock document governs every session. Those `.md` files are the project's lab notebook, and they're spread through this repo next to the work they describe.

This section covers how that system worked, what went wrong before it existed, and the real hardware bugs it caught.

## 1. The problem: AI over-engineering

My first attempt let the AI drive. Over **4 audit rounds the BOM grew from ~40 parts to ~100**. Each audit justified itself by finding "issues" (an OVP controller, a separate BMS IC, a pressure sensor, a 3.3 V switcher, star-ground partitioning, a Molex antenna pigtail…), and each fix added parts.

On **May 14, 2026 I reset the project** and wrote [`WCR_Project_Gameplan_SCOPE.md`](governance/WCR_Project_Gameplan_SCOPE.md): a scope lock that every later session had to read first.

## 2. The scope lock: three rules

| Rule | Text | Why |
|---|---|---|
| **1. Match reference complexity ±20 %** | The Chovery's PCB has ~40 parts, so mine must have 32–48 | The reference works and is field-proven. Doubling parts doubles failure modes |
| **2. One audit round per phase, maximum** | Fix CRITICAL; fix HIGH only if it's a single swap; *log* MEDIUM/LOW and move on. **Never re-audit with a different model** | "The first audit catches the real issues. The third audit invents problems." |
| **3. Challenge every added component** | "What specific failure occurs in V1 without this part?" If the answer needs the word *could*, don't add it | Stops theoretical edge-case creep |

It also had an explicit **IN / OUT list** (e.g. *OUT: LTC4368 OVP, MP1471, BMS IC, BMP280, external antenna*), a list of legitimate reasons to deviate (obsolete part, wrong voltage rating, hand-solder-hostile package, a real user requirement), a **decision log**, an **"AI session opening statement"** to paste at the start of every chat, and an **enforcement prompt** for when a session drifted:

```
STOP. Read WCR_Project_Gameplan.md Part 2 (Anti-Overreach Guardrails) and Part 7 ...
You are violating one or more of the following: adding components not on the reference unit
without a verified failure mode; running more than one audit pass on the same phase; ...
Reset to the current phase scope. ... Tell me: what is the single next action?
```

## 3. Phase-gated plan

```
✅ Phase 0  Reverse Engineering             → WCR_Phase1_Reverse_Engineering.md
✅ Phase 1  Scope & Gameplan                → WCR_Project_Gameplan_SCOPE.md
✅ Phase 2  Major Component Selection       → WCR_Phase2_MajorComponents.md      (audit: PASS)
✅ Phase 3  Passives & Full BOM             → WCR_Phase3_FullBOM (+ Group 5 patch)
✅ Phase 4  Schematic Capture (KiCad)       → 4 sheet docs + 4 audit sessions
✅ Phase 5  PCB Layout                      → Groups A–D planning + Layout_COMPLETE (3-tier audit)
✅ Phase 6  Fab & Assembly Order            → WCR_Phase6_OrderRecord.md
⬜ Phase 7  Firmware MVP
⬜ Phase 8  Bench bring-up (15-step power-on sequence)
◐  Phase 9–10 Chassis design / print / assemble
⬜ Phase 11 System integration test  ← where the project stopped (see section 10)
```

Every phase used the same loop: *read the gameplan → read the previous phase's output → re-read the guardrails → do this phase only → one audit → apply CRITICAL fixes → log the rest → save the `.md` → next phase.*

## 4. Session governance: the KiCad protocol

For the schematic and layout phases I added a session protocol ([`WCR_Phase4_KiCad_Protocol_SUPPLEMENTAL.md`](governance/WCR_Phase4_KiCad_Protocol_SUPPLEMENTAL.md); [`…_GEMINI.md`](governance/WCR_Phase4_KiCad_Protocol_GEMINI.md) is a copy prepared for a second assistant):

- **Operator profile:** EE undergrad, full technical vocabulary, medium Eeschema experience, *zero Pcbnew experience*
- **AI persona:** "Senior hardware mentor, not a yes-man." It must interrupt *before* complying if a net, trace width, or placement would cause damage or a silent failure
- **Output ratio per block:** 70 % computation (net validation, trace-width math, thermal), 22 % physical guidance (where, why, and the KiCad step), 8 % admin
- One functional block per session, and **no layout until ERC = 0 errors**

Each schematic sheet session started from a **Session Starter** ([`../04_…/phase4_sheet_docs/WCR_Phase4_Session_Starter.md`](../04_Schematic_KiCad_Eeschema/phase4_sheet_docs/WCR_Phase4_Session_Starter.md)) with the locked sheet architecture, case-sensitive net names, the GPIO map, the 22-label cross-sheet index, and a running open-actions table.

## 5. The pre-PCB audit: tiered, netlist-driven

The audit plan ([`WCR_Phase4_PrePCB_Audit_Plan.md`](audits/WCR_Phase4_PrePCB_Audit_Plan.md)) split the schematic review into focused sessions so each one fit in context and had a single job. **The exported KiCad netlist was the source of truth.** Every finding had to quote the netlist and cite a datasheet page (the "important pages" PDFs in [section 03](../03_Component_Selection_and_BOM/README.md#datasheets)).

| Tier | Check | Session |
|---|---|---|
| 0 | ERC baseline, global nets exist with exact case | 1 |
| 1 | All 22 hierarchical labels appear on exactly 2 sheets | 1 |
| 6 | Functional block completeness | 1 |
| 2A/2B | IC pin audit: TPS54331, AMS1117, AO4407A, ESP32-S3, 74LVC2T45, USB-C | 2 |
| 2C | IC pin audit: CN3704, AO3407A, SS54 | 3 |
| 2D | Passive cross-reference vs. datasheet / WEBENCH | 4 |
| 3/4/5/7 | Rail tracing, critical node topology, value math, WS7040 PWM level | 5 |

Audit rules pasted into each session: *flag CRITICAL only (prevents operation or destroys hardware); HIGH only if the fix is a single swap; no MEDIUM/LOW; no new components.*

Audit reports: [Session 1 – Structure](audits/WCR_Phase4_Audit_Session1_Structure.md) · [Session 2 – IC pins Sh1/Sh2](audits/WCR_Phase4_Audit_Session2_ICPins_Sh1_Sh2.md) · [Session 3 – Charger](audits/WCR_Phase4_Audit_Session3_ICPins_Sh3.md) · [Session 4 – MCU passives/WEBENCH](audits/WCR_Phase4_Audit_Session4_ICPins_Sh2_WEBENCH.md)

## 6. Bugs the audits caught before fabrication

Each of these would have killed the board, or a block of it, at first power-on:

| Severity | Bug | Consequence | Fix |
|---|---|---|---|
| 🔴 CRITICAL | TPS54331 **EN pin tied directly to +24 V** | EN abs max is 6 V; up to 29.6 V applied, so **U1 destroyed at power-up** | 100 k / 10 k UVLO divider (EN ≈ 2.18 V) |
| 🔴 CRITICAL | Buck feedback and LDO input on an **orphan net** `Net-(U4-VI)`, not `+5V` | Buck runs **open-loop**, LDO unpowered, **3.3 V rail dead** | Merged onto `+5V` |
| 🔴 CRITICAL | R_COMP **in parallel** with C_COMP | No Type-II zero; DC gain collapses from 800 V/V to ~9 V/V, so the **5 V loop is unstable** | Rewired in series |
| 🔴 CRITICAL | **AO3400A (N-ch)** used as the CN3704 switch | The CN3704 needs a P-channel high-side FET, so the **charger is dead on arrival** | AO3407A P-FET |
| 🔴 CRITICAL | R_SNS = **10 mΩ** | I = 200 mV / R → **20 A charge current** | 100 mΩ / 1206 → 2 A |
| 🔴 CRITICAL | DRV8874 **VREF tied to GND** (a regression introduced in an earlier revision) | I_TRIP = 0 A, so **neither motor can ever drive** | VREF → +3.3 V |
| 🔴 CRITICAL | Spray-pump flyback **diode reversed** | +5 V shorted through the diode and FET whenever the pump turned on (~94 A fault) | Cathode → +5 V |
| 🟠 HIGH | R_EOC = 47 kΩ | Charge terminates at 39 % of I_CH, so the **pack never fills** | 1 kΩ → C/10 |
| 🟠 HIGH | **No local VDD33 decoupling** at the ESP32 | 30 nH trace × 500 mA/100 ns Wi-Fi burst ≈ 150 mV sag, only 210 mV above brownout | Local bulk + bypass at the module (C_ESP_BULK 10 µF + C_ESP_BYPS 100 nF on the final board) |
| 🔴 CRITICAL (caught during capture) | TPS54331 non-sync buck **missing its catch diode** | PH rings negative (≈ −18.8 V est.) and destroys U1 | SS34 added |
| ⚠️ Note | GPIO35–37 marked "free" | On the **N8R2** module they're bonded to PSRAM | Spray pump moved to GPIO9 |

## 7. What I learned about engineering with AI

- **I'm the engineer; the AI is the tool.** Ask for options and tradeoffs, then decide. Left alone, it picks the most thorough option, which is rarely right for a V1.
- **Constrain before starting, not after.** "Design the power section, max 8 parts, match the reference" works far better than "design the power section".
- **Give it the netlist, not a description.** Netlist-grounded audits with datasheet page citations found real bugs. Vague "review my schematic" prompts produced theoretical ones.
- **One session, one deliverable, saved immediately.** The `.md` files *were* the project memory between sessions.
- **Describe physical symptoms, not theories,** especially during bring-up.
- **Know the AI's blind spot.** These rules kept the *electronics* lean and correct. But the gameplan put the mechanical and suction work (Phases 9–11) *after* the PCB. The AI audited what I asked it to audit, and nobody audited the physics risk that actually ended the project. See [section 10](../10_Why_Archived/README.md).

## Files

| Path | Contents |
|---|---|
| [`governance/WCR_Project_Gameplan_SCOPE.md`](governance/WCR_Project_Gameplan_SCOPE.md) | The scope lock: mission, success criteria, guardrails, 11-phase plan, decision log, AI usage tips |
| [`governance/WCR_Phase4_KiCad_Protocol_*.md`](governance/) | Session protocol for the schematic and layout phases |
| [`audits/`](audits/) | Pre-PCB audit plan and the four audit session reports |

Other phase deliverables live with their work: [02](../02_Reverse_Engineering_Chovery_CL-1/WCR_Phase1_Reverse_Engineering.md) · [03](../03_Component_Selection_and_BOM/WCR_Phase2_MajorComponents.md) · [04](../04_Schematic_KiCad_Eeschema/phase4_sheet_docs/) · [05](../05_PCB_Layout_KiCad_Pcbnew/pre_layout_planning/) · [06](../06_Fabrication_JLCPCB/WCR_Phase6_OrderRecord.md)
