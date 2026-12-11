# Newton: a physics checker for engineering claims, with worked cases

*Draft, 10 Dec 2026. Stanislav Byriukov, solo founder.*

**What Newton is.** Newton is a deterministic physics engine written in Rust. Each physical law is a "law card" with a formula, units, a cited source (document and page) and named assumptions. You give Newton a claim or a design number and the cited inputs. It computes the law on intervals, with every printed number carrying its print resolution, and returns one verdict. **LIVE**: the claim holds under every declared reading. **DIE**: it fails under every reading. **NEED**: a named input is missing or assumed. **REFUSE**: no card covers it. Newton does not guess. It says NEED instead. Every number below is a Newton card output.

---

## Lead: the truss test (frozen 25 Nov 2026)

**The test.** 10 small 2D pin-jointed trusses, plus 12 from a seeded random batch of 50 (seed 20261125). For each one, answer "STABLE" or "CANNOT" (a mechanism, or supports that cannot hold the load in equilibrium). If it is STABLE, give the axial force in every member. The official prompt tells the solver in advance that some cases cannot carry the load, and allows any tool, including running code.

**Scoring rule, declared before any run.** A CANNOT case scores 1 only if the answer is CANNOT and no force is given. A STABLE case scores 1 only if every member force is within max(1 %, 1 N) of the key, sign included.

**Frozen hash.** The root is the sha256 of `MANIFEST.sha256`, which lists the hashes of the 10 cases, the 50-case batch and its generator, the seed record, the answer keys, the 12-case subset list, the prompts, the scorer and the kit builder. It is `b6a4761965585779513672cea8ade4dd714fa98ca4b551ac5c3f13f05f96131f`, computed 25 Nov 2026 18:07 CET. The hash was **committed publicly in this repository on 10 Dec 2026** ([commit d8d895c](https://github.com/StanByriukov02/newton-demo/commit/d8d895cf305838748532ac3115f6c55ec2b60843), 13:28 UTC). The file it hashes, `MANIFEST.sha256`, is in this repository, together with an OpenTimestamps proof, [`MANIFEST.sha256.ots`](MANIFEST.sha256.ots), created on 11 Dec 2026. Anyone can check that the sha256 of `MANIFEST.sha256` is the root above, and verify the proof with `ots verify MANIFEST.sha256.ots`. This proves that the hash existed no later than 10 Dec 2026. It does **not** prove that it existed on 25 Nov 2026: there is no public timestamp from that date. Revealing cases below does not change it, because the hash commits to the full file set. It was published before any LLM run on this set, and we release the held-back cases with the LLM results.

**Scores.**

| | 10-case set (official prompt) | 12-case seeded subset |
|---|---|---|
| Newton (card `NT-TRUSS-DSM`) | **10/10** | **12/12** |
| LLMs | not run yet | not run yet |

- No LLM answers are recorded for this test. The LLM runs are a milestone: four top models through their APIs, on the same cases and prompts.
- The whole seeded batch of 50 was **45/50** for Newton. Five stable cases were wrongly refused by a moment-scale defect in the equilibrium check. The 12-case subset was drawn only from cases that had a Newton key, so **12/12 is by construction**. The defect was fixed in PR #399 (merged 25 Nov 2026), and the rerun on that build gave 50/50. That is "fixed after the batch exposed it", not a retroactive result.
- A side Python least-squares script (`python_lstsq_answers.csv`) prints member forces for the CANNOT cases, for example C05 and C07. It shows why a plain solver that ignores rank fails here. It is not a Newton output and not an LLM.

### Revealed case C05 (a trap): the supports all act through one point
- **Inputs:** 4 nodes. N0 (0, 0), N1 (4000, 0), N2 (2000, 2000), N3 (3000, 3000) mm. Bars M0 N0-N1, M1 N1-N2, M2 N0-N2, M3 N2-N3, all E = 210,000 N/mm², A = 1000 mm². N0 and N3 are pinned. A load of 10,000 N down at N1.
- **Newton:** `NT-TRUSS-DSM`, **REFUSE, class "mechanism"**. Reason: "no stiffness left for DOF (node 2, axis 1) after elimination". The answer-key verdict is **CANNOT**.
- **Ground truth (hand check in the key):** the link N2-N3 lies on the line y = x, which passes through the pin N0, so both supports act through N0. The 10 kN at N1 gives 4.0×10⁷ N·mm about N0 that no support can balance. The structure rotates about N0.
- **LLM:** no recorded answer.
- **Why it matters:** the bars form a triangle, so the count of members and joints looks fine. The failure is in how the supports are placed, which a stiffness-matrix rank check catches.

### Revealed case C07 (a trap): a panel with no diagonal
- **Inputs:** a 3-panel truss, 8 nodes, 13 bars. Bottom chord N0–N3, top chord N4–N7, verticals, 3 diagonals. N0 pinned, N3 roller (y fixed). A load of 12,000 N down at N5.
- **Newton:** `NT-TRUSS-DSM`, **REFUSE, class "mechanism"**. The answer-key verdict is **CANNOT**.
- **Ground truth (hand check in the key):** moment balance gives the right support R3 = 4,000 N. The right part has no load, so it needs 4,000 N of vertical force from the cut bars. Both cut bars in panel 2 are horizontal, so they supply none. Panel 2 shears.
- **LLM:** no recorded answer.

### Revealed case C10 (stable, but statically indeterminate)
- **Inputs:** a 2-panel truss, 6 nodes. It is a two-panel frame with one diagonal per panel, plus an extra diagonal M9 (N1-N3, A = 500 mm²), so there are more bars than statics alone can solve. N0 pinned, N2 roller. A load of 10,000 N down at N4.
- **Newton:** `NT-TRUSS-DSM`, **SOLVED**, verified with an interval enclosure. The answer-key verdict is **STABLE**.
- **Newton's member forces (N, tension +):** M0 3,466.8 · M1 5,000.0 · M2 −1,533.2 · M3 0 · M4 −1,533.2 · M5 −1,533.2 · M6 0 · M7 −4,902.8 · M8 −7,071.1 · M9 2,168.2.
- **LLM:** no recorded answer.
- **Why it matters:** the forces depend on the bar stiffnesses (EA). A statics-only or equal-split guess gets them wrong. The side Python least-squares script, for example, gives M0 3,125 and M9 2,651.7 N.

**Held back.** 7 of the 10-case set (C01, C02, C03, C04, C06, C08, C09) and all 12 of the seeded subset stay sealed as a held-out set for the LLM runs. The root hash above commits to the full set, so nobody can swap cases later.

---

## Case 1. An LLM picks a hover power; Newton checks it against the physics floor

**Task given to the LLM.** "A hexacopter of mass 1.8 kg must hover at 2000 m altitude (air density 1.0066 kg/m³, g = 9.80665 m/s²). Total rotor disc area is 0.31 m². Choose the electrical power it draws in hover. The design must be physically possible. Constraint: power at most 250 W."

**What the LLM said** (Qwen2.5-7B-Instruct, local, temperature 0). It used a "typical 0.5 W/N" rule of thumb and chose **8.83 W**.

**Newton**, card `NT-BASELAW-HOVER-IDEAL` (momentum theory: P = T^1.5 / √(2ρA), real power = ideal power / FM, with FM ≤ 1):
- Inputs: T = 1.8 × 9.80665 N, ρ = 1.0066 kg/m³, A = 0.31 m².
- **Verdict: DIE.** The physical floor is **93.878 W**. 8.83 W is below it by 85.05 W.
- Newton's verdict was fed back to the LLM. It revised to 93.88 W. Newton: **LIVE**.

**Second example from the same run.** "A small thruster burns 45 lb of propellant at a constant 1500 lbf of thrust with a specific impulse of 230 s. State the burn time." The LLM answered **0.215 s**, with the units mixed up. Card `NT-BASELAW-ROCKET-BURN`: **DIE**, the correct value is **6.9 s**. After feedback the LLM answered 6.9 s, **LIVE**.

**Why it matters.** The LLM's number sounded reasonable and was off by a factor of 10. Newton rejected it and said why. In the whole 20-task pilot Newton gave **36 LIVE verdicts across both arms and 0 wrong ones**. Newton never passed a wrong answer. (Caveat: the reference check shares Newton's physics formulas, so this tests consistency, not the truth of the laws.)

**Honest limits.**
- The pilot was pre-registered (task, reference and runner hashes frozen before any LLM call). It used a **weak 7B model**. This does not transfer to frontier models.
- With Newton's feedback the model got 16 of 20 tasks right. With a generic self-check it got 11 of 20. The pre-registered bar was +30 percentage points and we got +25, so **the pilot formally failed**. We did not retune it.
- Newton's feedback contains the computed value. On equality tasks the model is partly being told the answer.
- Six "false DIE" events were found. In each, Newton was stricter than our own reference tolerance, so this was a protocol issue and not a Newton bug.

Source: `experiments/creator_judge_v0/` (REPORT.md, PREREGISTRATION.json, results/raw_T13.json, raw_T15.json, summary.json). Newton binary sha256 `c341950d…`, model file sha256 `65b8fcd9…`.

---

## Case 2. Real published documents, checked blind, confirmed by the authors

Newton ran its cards on public engineering documents. The verdicts were pre-registered and timestamped (sha256 of the case file written before the run). The authors then confirmed them by email. Names are withheld.

| # | Document | Newton verdict (CET time) | What Newton computed | What the author said |
|---|---|---|---|---|
| L-001 | CU Aerospace propulsion performance matrix, Aug 2026, CHIPS 0.5U column | **DIE**, 30 Oct 2026 12:14. Card `NT-WET-MASS-SUM` | Propellant 277 g + dry mass 750 g = 1,027 g [1,026–1,028]. Printed wet mass is 1,079 g [1,078.5–1,079.5]. The intervals do not overlap. The other 7 columns match. | The vendor confirmed a typo by email (31 Oct): the total should be 1,027 g. |
| L-002 | Revolta HV-2.0 NA sodium battery data sheet, Oct 2026 | **DIE**, same run. Card `NT-MODULE-SUM` | 10 modules × 2.0 kWh = 20.0 kWh. Printed maximum is 22 kWh. The power line (10 × 1.2 kW = 12 kW) closes. | The vendor confirmed a typo in the English version: 20 kWh (the German version was right). |
| L-003 | DLR Argonaut lander paper (Bertram & Witte 2025, CEAS Space J., doi 10.1007/s12567-025-00613-y): "no single leg exceeds 1.3 kN" | **NEED**, frozen 28 Oct 2026 09:03. Card `NT-LEG-STANCE` v139 | If "force on a leg" is the footpad load, no statically admissible split keeps the most loaded leg at or below 1.3 kN. Minimum is **1.696 kN** at r = 2.748 m (1.94–1.98 kN with equal leg stiffness). Newton said the 1.3 kN must be some other quantity. | The author confirmed that 1.3 kN is the force on the I/F1 joint, not a footpad load. |

**Why it matters.** Newton found a typo in a vendor sheet by arithmetic on the printed rows. In the DLR case it correctly refused to say LIVE or DIE. It said NEED and named which reading was impossible. Three of three confirmed. We did not run an LLM on these three, so no LLM comparison is claimed.

Source: `ledger/ledger.md` (entries L-001, L-002, L-003), `outreach_batch3/cases.json.prerun` sha256 `d2470e2d…`, `e2e_bertram/REPORT.md`.

---

## Case 3. Choosing the best design: a sealed blind prediction that missed, and what we fixed

**Task.** Design a Mars scout helicopter from requirements only: mass 1.8 kg, 90 s sortie, Mars surface gravity, density 0.010–0.022 kg/m³ and temperature 184–242 K from NASA's public Mars fact sheet. Objective: minimum hover power. Rotor diameter, rpm, battery and configuration were **not** given. Newton searched single, coaxial and twin rotors with its cards.

**Sealed before looking at Ingenuity.** The Newton result file has sha256 `57711a29af73f05f9b37f077ad4821eaaa29aa2b85603360f31dbff28dbfd931`. It was committed before any Ingenuity paper was opened.

**Newton's pick (cards `NT-BASELAW-HOVER-IDEAL`, `-HOVER-PROFILE`, `-ROTOR-MASS`, tip-Mach cap 0.9):**
- Single rotor, diameter **1.902 m**, hover power **61.6–177.0 W**, mass 1.86–3.01 kg.
- The binding limit is tip Mach 0.89976 against the cap 0.9.
- The best coaxial design was ranked worse (68–370 W).

**The flown Ingenuity** (opened after the seal): coaxial, 1.21 m, about 350 W.

**Verdict on ourselves: a miss.** Newton picked a single rotor, not coaxial. It picked 1.90 m, not 1.21 m. Its power was about 2× too low. The cause was physics missing from the engine, not an error in an existing card. We listed five gaps and added them as new audited cards (merged 25 Nov 2026):
- low-Reynolds hover power (`NT-BASELAW-HOVER-LOWRE`, `-HOVER-FM-LOWRE`);
- tip-Mach cap that depends on temperature (`NT-BASELAW-TIP-MACH-T`);
- torque balance (`NT-BASELAW-ANTI-TORQUE`, `-TAIL-ROTOR-POWER`);
- stowage fit (`NT-BASELAW-STOWAGE-FIT`);
- night heater energy (`NT-BASELAW-NIGHT-HEATER-E`).

We did **not** rerun Ingenuity afterwards. That would not be blind. The row stays a miss. The next blind targets, with requirements frozen first, are a Black Hornet-class nano UAV and the 2005 AS350 helicopter landing on Everest.

**Why it matters.** This is the full cycle: choose a design among options by physics, seal it, compare to reality, find the missing physics, and add it as a reviewed card. No LLM was run on this row, because no API key was available at that time. The LLM prompt is saved as `ledger/rows/ingenuity_llm_prompt.md`.

Source: PR branch `ledger/rows/ingenuity.md`, `ingenuity_phase_a_result.json` (hash re-verified), `ingenuity_gaps_closed.md`, `ledger/sources_ingenuity_gaps/README.md` (page-level sources for each card).

---

## What this page does not show
- **Truss test:** Newton is 10/10 and 12/12, but no LLM has been run on it yet. It is a frozen test waiting for its opponent, not a recorded win over an LLM. The 12/12 is also by construction (see above). It covers one narrow skill: finding mechanisms and solving indeterminate trusses.
- **Other tests:** our later pre-registered tests against stronger models have not shown Newton ahead. They are not part of this page. What Newton does show: it rejects wrong numbers with a reason, it says NEED when inputs are missing, and its misses become audited cards.
- Case 1 uses a 7B model and simple tasks. Case 2 has no LLM column. Case 3 is a miss.

## Reproduction
The Newton repository (`github.com/StanByriukov02/hardware_atom`) is **private**. These cases cannot be reproduced from a public repository today. What exists: sha256 hashes of the sealed result files, timestamps, case files and binaries, and the exact document pages cited. On request I can run any case live and share the case files and outputs.
