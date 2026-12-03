# Framework: scoring durable human value in applied-maths tasks

Status: **FIXED** before scoring (see §9 for the freeze record). Any later change is logged in §10 as a deviation, with its reason.

This is a judgement framework, not a predictive model. No study has validated a combined multi-heuristic score against outcomes (Frank, Ahn & Moro 2025 found single exposure measures explain at most ~11% of unemployment-risk variation out of sample, with weights that shift). So the framework has three aims: make each judgement explicit and tied to evidence, combine judgements with transparent rules rather than learned weights, and report how much the conclusions move when the rules move.

---

## 1. Design principles (from the prior review)

1. **Tasks, not occupations.** All scoring is at task level; fields are aggregated by share of working time.
2. **Capability is not displacement.** Capability (CAP) is one gate among several. Exposure alone did not predict BLS growth (Anthropic, Mar 2026); only 23% of wages in vision-exposed tasks were cost-effective to automate (Svanberg et al.).
3. **Conjunctive mechanisms.** A task loses human time only if AI can do it *and* it pays *and* it is allowed *and* demand does not absorb the productivity gain *and* no human bottleneck remains. That is a gate structure, so the flag uses AND logic, not a weighted sum.
4. **No single opaque score.** The primary ranking is a readable quantity (share of working time in durable-moat tasks). Weighted composites appear only as *variants* inside the robustness analysis.
5. **Design against the LLM-scoring failure mode.** Yin, Vu & Persico (NBER w35110, 2026) showed frontier LLMs applying the same rubric diverge 3.6-fold. The scorer here is an LLM. Safeguards in §7 are therefore mandatory, and the report must say plainly that scores are evidence-anchored judgements, not measurements.

---

## 2. Factor set: what is in, what is out, and why

### Task-level factors (scored 0–3 per task)

| Code | Factor | Role | Evidence status (prior review) |
|---|---|---|---|
| CAP | Current AI capability on the task | Exposure gate | A-grade benchmarks exist for many tasks; shifting fast |
| ECO | Economics of automating (volume, integration cost, data access) | Exposure gate | Cost-effectiveness: "timing, not endpoint" |
| INS | Institutional moat (legally/contractually required human sign-off, liability, licensing) — counted only to the extent sign-off scales with output | Moat | "Timing, not endpoint" |
| DEM | Demand response (Jevons) — counted only if a human stays in the loop per unit of output | Moat | Robust |
| STR | Structural moat: context, tacit knowledge, relationships, negotiation, in-person trust, accountability for judgement | Moat | Weakened/strong-but-shifting; split from verification below |
| VER | **New (split from STR).** Verification burden: errors are costly *and* AI output can only be checked by an expert redoing much of the work | Moat | C-grade field evidence (jagged frontier; METR 2025 RCT; O-ring theory) |
| ADO | Adoption speed in the sector | Timing modifier (not in flag) | Strong but shifting |

### Field-level factors (scored 0–3 per field; context, not in the primary ranking)

| Code | Factor | Note |
|---|---|---|
| CRW | Crowding: is supply rushing in? | The **only** place sentiment (grade E) is allowed; B-grade completions/applicant counts preferred |
| TRN | Transferability to neighbouring careers | Robust heuristic (general vs specific human capital) |
| LAD | Junior ladder: are juniors hired, and does junior work still build judgement? | Entry-level effect is the clearest labour signal so far (Stanford DEL), though contested (Warwick CAGE) |

### Derived (not separately scored)

- **EXP (Autor–Thompson direction).** For each field: are the high-risk tasks the *inexpert* part of the job (→ fewer, better-paid jobs) or the *expert* part (→ more, lower-paid jobs)? Derived from which tasks are flagged and their position on the junior/senior axis. Reported on field cards with "untested for generative AI" caveat.
- **Moat type and decay class** (§5).

### Candidates considered and the decision

| Candidate | Decision | Reason |
|---|---|---|
| AI autonomy level needed | **Folded into CAP anchors** | CAP 3 means autonomous end-to-end; CAP 2 means most of it with light review. Separate factor would double-count. Ide & Talamas: autonomy level changes *who* benefits (novices vs experts) — used in LAD. |
| Cost of checking AI output vs doing the work | **Added as VER** | Distinct mechanism with field evidence (Dell'Acqua et al.: 19 pp worse outside the frontier; METR 2025 RCT: experienced developers 19% slower with AI). Lumping it into STR hid the mechanism that matters most in high-stakes maths work. |
| Cost of errors / stakes | **Folded into VER** | Stakes only protect humans when errors are hard to detect; cheap-to-check high-stakes output is not a moat. |
| Availability of digital training data | **Folded into CAP evidence and decay class** | Affects how fast CAP rises and how fast tacit knowledge erodes; not an independent present-day barrier. |
| Physical / in-person share | **Folded into STR** | Near zero across applied-maths work; a separate column would be all zeros. |
| Expert vs inexpert part removed | **Derived (EXP)** | Field-level consequence, not a task property. |
| AI inference cost trajectory | **Dropped as a factor; used in ECO decay class** | Global trend common to all tasks; does not discriminate between tasks. |
| Lindy effect, "2.5-year skill half-life", WEF skill lists | **Excluded** | Folklore/opinion grade. |
| "Routine = at risk" | **Excluded** | Inverted for cognitive work. |
| Raw exposure scores (Felten, Eloundou, Webb) | **Excluded as inputs** | Weak predictors; LLM-rated variants unstable. May be cited as context only. |
| Human-made premium | **Excluded** | Niche size unknown; not relevant to B2B analytical work. |
| Social skills generically | **Narrowed into STR** | Holds only for in-person, high-trust work (prior review: weakened). STR scores negotiation/trust only where it is the binding part of the task. |

---

## 3. Definitions and anchors

Each anchor has an applied-maths example. "Typical grade" is the best evidence grade usually achievable for that factor.

### CAP — current AI capability (best public evidence, as of Dec 2026)
Definition: how much of the task, as actually performed in industry, a frontier AI system (with tools/agents) does to acceptable quality today, judged from benchmarks on comparable tasks and documented deployments.
- **0** AI fails, or helps only marginally (e.g., choosing which business problem is worth modelling; original theory with no template).
- **1** AI assists substantial sub-steps but a human does the core (e.g., drafting a statistical analysis plan from a protocol: useful first draft, expert rewrite).
- **2** AI does most of the task with expert review and fixes (e.g., writing solver code for a well-specified MILP; implementing a training loop from a paper).
- **3** AI reliably does it end to end with light or spot review (e.g., text-to-SQL extraction on a documented warehouse; standard dashboard builds).
Sources: METR time horizons, GDPval, Remote Labor Index, task benchmarks (BIRD/Spider 2.0, MLE-bench, RE-Bench, PaperBench, OR formulation benchmarks, SciCode, FEABench), deployment case studies. Typical grade: **A** for code-like tasks, **C/D** for judgement tasks.

### ECO — economics of automating
Definition: whether automating the task is cheaper than human time *after* integration, data access, oversight and error costs other than verification (which is VER).
- **0** Not worth it: rare, bespoke, poorly digitised, or integration costs dominate (e.g., one-off model of a unique plant).
- **1** Worth it only for large firms or high-volume variants.
- **2** Cheaper in most settings; tools exist; firms are starting to switch.
- **3** Clearly cheaper and already happening at scale (e.g., automated reporting; code generation for standard pipelines).
Sources: vendor deployments, cost studies (Svanberg-style), Anthropic Economic Index automation share, inference price trends. Typical grade: **C/D**.

### INS — institutional moat
Definition: a law, regulation, standard or binding contract requires a named qualified human to perform or sign off the task, and that requirement scales with output (each study, model, design, opinion).
- **0** None (internal analytics; ML research).
- **1** Soft norms or internal governance only, or sign-off exists but does not scale (one sign-off for many outputs).
- **2** Regulatory expectation of qualified human responsibility, scaling with output, but the content of the work can be AI-produced (e.g., model validation under SR 11-7 / PRA SS1/23: independent validation per model).
- **3** Named, qualified, legally accountable human required per output (e.g., ICH E9 qualified statistician responsible for a trial's statistics; signing/appointed actuary; engineer of record on a certified design).
Sources: regulations, guidance documents, standards. Typical grade: **A/B for existence of the rule** (graded as primary documentary evidence, recorded as "A-doc"), D for how binding it is in practice. *For grade mix reporting, regulatory text is counted as grade A (direct documentary evidence).*

### DEM — demand response (Jevons), conditional on human-in-loop
Definition: if AI makes this task cheaper, does total demand for it rise enough that human time on it holds or grows, given that a human remains in the loop per unit?
- **0** Fixed volume, and/or no human per unit: cheaper output means fewer humans (e.g., routine recurring reports).
- **1** Some volume growth but human share per unit falls faster.
- **2** Volume clearly expands (more models, more scenarios, more trials analysed) and a human stays per unit (e.g., more optimization use-cases opened up, each needing scoping).
- **3** Strong latent demand and a human per unit is structurally required (e.g., every new trial still needs a designing statistician; growth in trial counts).
Sources: postings/employment trends for the task's occupation (B), market growth data (D), demand studies. Typical grade: **B/D**.

### STR — structural moat (context, tacit knowledge, relationships, accountable judgement)
Definition: the binding constraint on the task is human context, organisational knowledge that leaves little digital trace, trust relationships, negotiation, or owning a judgement call.
- **0** None: all inputs are digital and well specified.
- **1** Some context needed but easily written down / transferable to AI.
- **2** Substantial tacit or relational component; AI can contribute but a human is usually the bottleneck (e.g., translating a manager's messy problem into the right objective and constraints).
- **3** The human *is* the task: negotiation, trust, accountability for a decision that changes operations (e.g., defending a model to a risk committee; convincing a plant manager to change schedules).
Sources: case studies, practitioner reports, task descriptions. Typical grade: **C/D**.

### VER — verification burden
Definition: errors in this task are costly *and* checking AI output requires an expert to redo or deeply re-derive much of the work (so automation saves little expert time; O-ring logic).
- **0** Errors cheap or output trivially checked (e.g., a SQL query checked against known totals).
- **1** Checking is cheaper than doing, and errors are moderate.
- **2** Errors costly; checking needs expertise and substantial effort (e.g., verifying a new PDE discretisation converges and is consistent; checking a backtest is not overfit).
- **3** Errors very costly (safety, regulatory, capital) and checking ≈ redoing (e.g., validating a pricing model under stress; independent V&V for certification).
Sources: field experiments (jagged frontier, METR RCT), case studies, error-cost literature. Typical grade: **C/D**.

### ADO — adoption speed in the sector (timing modifier)
- **0** Slow: years; regulated, conservative, data locked.
- **1** Pilots; selected teams.
- **2** Spreading: mainstream tooling in many firms.
- **3** Fast: already standard in workflows.
Sources: Anthropic Economic Index (observed use), surveys, vendor reports. Typical grade: **A (observed usage) / D (surveys)**.

### Field-level anchors
- **CRW** 0 supply falling relative to demand · 1 balanced · 2 inflows rising faster than demand · 3 a rush (surging applications/completions, hype). Grade: B for completions/applicants, E for sentiment.
- **TRN** 0 skills specific to one niche · 1 one adjacent field · 2 two or three adjacent fields · 3 broad (most quantitative careers open). Grade: D (O*NET related occupations, mobility studies).
- **LAD** 0 junior tasks automated and juniors not hired · 1 juniors hired but junior work no longer builds judgement (AI drafts, junior checks) · 2 juniors hired; ladder narrower but still formative · 3 healthy ladder with formative junior work. Grade: B/C.

---

## 4. Interactions and the combination model

### Known interactions (encoded in the anchors, so they are not double-counted)
1. **Jevons needs a human per unit.** DEM ≥ 2 only if a human remains in the loop per unit of output. Otherwise DEM ≤ 1 regardless of volume growth.
2. **Sign-off protects headcount only if it scales with volume.** INS ≥ 2 only if sign-off is per output. A single sign-off over many AI outputs scores INS = 1.
3. **Cheap checking erodes the ladder.** If CAP ≥ 2 and VER ≤ 1 on tasks traditionally done by juniors, LAD is scored down even if the field is otherwise healthy (juniors become checkers; MIT 2026 patent-lawyer result; Ide & Talamas).
4. **Adoption and economics change timing, not the endpoint.** ADO is excluded from the flag. ECO is in the flag (it decides whether displacement happens *now*) but economic moats get the shortest-but-one decay class.
5. **High verification burden caps the economics.** If VER = 3, ECO cannot exceed 2 (expert review time eats the saving).
6. **Capability and verification are not independent.** As CAP rises, verification becomes easier in some tasks (AI cross-checks). VER is scored on present evidence; this is a known source of decay noted in the moat type.

### Choice of combination model: gate (chain) model, with a probabilistic chain as a variant
- **Chosen: gate model.** The displacement mechanisms are conjunctive (principle 3), every gate is readable, and it needs only ordinal judgements, which is all the evidence supports.
- **Rejected as primary: probabilistic product.** It needs calibrated probabilities per factor that the evidence cannot supply, and multiplies judgement errors. It is kept as a robustness variant with a fixed score→probability map.
- **Rejected: weighted sum.** Opaque, compensatory (a high moat score could offset near-certain capability), and weights cannot be learned (no validated outcome data).

### Flag rule (pre-stated)
A task is **HIGH-RISK** iff `CAP ≥ 2 AND ECO ≥ 2 AND INS ≤ 1 AND DEM ≤ 1 AND STR ≤ 1 AND VER ≤ 1`.

(Same as the draft rule, with VER added because it was split out of STR. Any task the draft rule would flag is also flagged here unless VER ≥ 2.)

A task is **AT RISK LATER** iff it is not high-risk now but would be if CAP rose by 1 (capability trend scenario, ~2–3 years at current METR doubling rates) — i.e., its only barrier is capability or economics.

---

## 5. Moat type and decay class

Each non-flagged task gets the **most durable moat that is holding** (score ≥ 2), in this order:

| Moat type | Holding condition | Decay class |
|---|---|---|
| Structural | STR ≥ 2 | Years |
| Verification | VER ≥ 2 | Years (erodes as AI self-checking improves) |
| Demand | DEM ≥ 2 | Years |
| Institutional | INS ≥ 2 | Slow, then all at once |
| Economic | ECO ≤ 1 (and no moat above) | 1–2 years |
| Capability | CAP ≤ 1 (and no moat above) | Months |

Flagged tasks get moat type "none".

**Durable-moat task** (primary definition): not flagged, and at least one of STR, VER, DEM, INS ≥ 2.

---

## 6. Ranking method

### Primary metric
**Durable-moat share (DMS)** of a field = Σ time share of durable-moat tasks. Reported with **high-risk share (HRS)** and **at-risk-later share**.

Why: it is readable ("x% of your working week sits behind a durable moat"), it needs no weights, and it follows the task-not-occupation rule.

### Comparison of candidate methods (all computed; primary shown first)
| Method | Strength | Weakness | Use |
|---|---|---|---|
| Durable-moat time share | Readable; no weights | Threshold effects at score 2 | **Primary** |
| Probabilistic chain | Smooth; partial moats count | Needs score→probability map (assumed) | Variant |
| Pareto dominance (field profile of time-weighted factor means) | Assumption-light | Often incomparable; gives a partial order only | Reported as dominance relations |
| Lexicographic (INS → STR → VER → DEM, then −CAP) | Transparent priority | Brittle; one factor decides | Variant |
| Random-weight composite (moat factors minus exposure factors) | Explores "all plausible weightings" | Composite is opaque per draw | Variant only (never shown as a score) |

Probabilistic-chain map (fixed in advance): P(AI capable) = CAP/3; P(economic) = ECO/3; P(no institutional block) = 1 − INS/3 · 0.9; P(demand does not absorb) = 1 − DEM/3 · 0.9; P(no structural bottleneck) = 1 − STR/3 · 0.9; P(no verification bottleneck) = 1 − VER/3 · 0.9. Task displacement probability = product. Field score = 1 − time-weighted displacement probability. (0.9 keeps a moat of 3 from being absolute.)

### Robustness (SMAA-style rank acceptability)
Monte Carlo, N = 20,000 draws. Each draw samples:
1. **Score uncertainty.** Each score moves by −1/0/+1 with probabilities by confidence: high 0.1/0.8/0.1; medium 0.2/0.6/0.2; low 0.3/0.4/0.3 (clipped to 0–3). "Unknown" scores are drawn uniformly from 0–3.
2. **Time-share uncertainty.** Dirichlet with concentration 25 × point shares per field.
3. **Rule variant** (uniform over): (a) primary durable rule; (b) durable requires score 3 (not 2); (c) institutional moats not counted as durable; (d) capability +1 scenario applied to every task; (e) probabilistic chain; (f) random-weight composite with Dirichlet(1) weights over {INS, DEM, STR, VER, CAP, ECO}; (g) lexicographic; (h) leave-one-moat-out (added pre-scoring, §10).
Outputs: rank acceptability matrix (share of draws each field ranks 1st…kth), median and 80% interval of DMS per field, and pairwise P(field i ranks above field j). A pairwise comparison is called **robust** if P ≥ 0.8, **fragile** if 0.6 > P > 0.4.

---

## 7. Scoring reliability safeguards (no measurement available)

1. **Evidence required.** Every score cites a short source reference and an evidence grade (A–E). No source → score recorded as "unknown" with reason.
2. **Confidence rule.** High = A/B evidence on the task or a close analogue; Medium = C evidence or A/B on an adjacent task; Low = only D/E or inference. Confidence drives Monte Carlo perturbation width.
3. **Order of scoring.** CAP is scored for all tasks from the capability dossier and saved separately before the institutional, labour and task-case dossiers are opened for scoring. (Limitation: the research agents' short summaries arrive in the same session, so this separation is partial; recorded in limits.)
4. **Anchored, not holistic.** Each score is assigned by matching to the anchor text, not by overall impression; the interaction rules in §4 are applied mechanically afterwards (a script checks them).
5. **Second independent pass.** A separate agent, given only this framework and the evidence dossiers (not the first-pass scores), scores a random sample of ~12 tasks. Report exact agreement, within-1 agreement, and quadratic-weighted kappa per factor; and how many flags change. Caveat: same model family, so this estimates *intra*-model consistency and overstates true reliability (Yin et al. found cross-model divergence).
6. **Flags and rankings are computed by script** from the CSV and these rules, never hand-set.
7. **Separation of evidence and inference** in the CSV: `source` holds evidence; `note` holds inference.

---

## 8. Lessons from existing combined systems

| System | What it does | Failure / limit | Borrowed | Avoided |
|---|---|---|---|---|
| Frey–Osborne (2013) | Expert labels 70 occupations; classifier extrapolates automatability | Failed backtest (underwriters 0.99 → +51% by 2025); occupation-level; capability-only | Explicit bottleneck list (perception, creativity, social) → STR | Occupation level; capability = displacement |
| IMF complementarity-adjusted index (Pizzinelli et al. 2023) | Exposure adjusted by "shielding" (context, responsibility) | Shielding weights assumed | Exposure × shielding split → gates vs moats | Fixed shielding weights |
| Frank, Ahn & Moro ensemble | Combines measures; tests out of sample | ≤~11% explained per measure; weights shift | Ensemble mindset → random-weight robustness | Fixed learned weights |
| Anthropic "observed exposure" | Usage-based, task-level | Measures use of one provider; drift | Observed use as A-grade CAP/ADO evidence | Treating usage as displacement |
| Svanberg et al. cost model | Cost-effectiveness of automation | Vision only; costs fall | ECO factor | Treating cost barrier as permanent |
| Stanford WORKBank | Worker desire + expert-rated capability; Human Agency Scale | Survey-based; desire ≠ outcome | Autonomy levels in CAP anchors | Using worker preference as a moat |
| LLM-rated exposure (Eloundou et al.) | LLM labels task exposure | 3.6× cross-model divergence (Yin et al.) | — | Holistic LLM scoring without evidence |

---

## 9. Freeze record

- Fields: Operations research; ML research; Quant finance; Biostatistics; Scientific computing/simulation; Control — Data analytics; **Added: Actuarial science** (the brief suggests it; strong licensing moat makes it an informative contrast for INS).
- Task lists: as in the brief, plus actuarial (pricing models; reserving; capital modelling; experience studies & data prep; signed opinions & regulatory reporting; management/regulator communication). Changes after task research are logged in §10.
- Rules frozen: §4 flag rule, §5 moat order, §6 metrics/variants/perturbation table, §7 safeguards.
- Verification of prior-review figures is appended in §11 before scoring; it may change *citations*, not rules.

## 10. Deviation log
All entries below were made **before any task was scored**.

1. **Leave-one-moat-out variant added** to the robustness set (§6, variant h): each draw drops one of STR/VER/DEM/INS from the durable definition. Reason: the IMF C-AIOE leave-one-out check showed that dropping one component flipped the sign of a key correlation (verification dossier, Job 2a).
2. **Reliability threshold stated** for the second scoring pass: report Krippendorff's ordinal α per factor; α ≥ 0.80 = reliable, 0.667–0.80 = tentative, < 0.667 = unreliable, and that factor's scores get "low" confidence in the Monte Carlo. Reason: Krippendorff (2004) conventions; LLM judges self-consistent but weakly valid (Tiwari 2026; Haldar & Hockenmaier 2025).
3. **Task list changes** (from the task research):
   - ML research: added "Build datasets, evals and research infrastructure" (5%).
   - Biostatistics: added "Interim analyses and data monitoring committee support" (8%) and "Protocol review and cross-functional meetings" folded into "interpret with clinicians". CDISC programming kept as one task at 20% of a statistician's time; the statistical-programmer role (≈70% programming) is discussed on the card, not added as a field.
   - Scientific computing: added "Geometry preparation and meshing" (18%); "implement numerical solvers and HPC code" covers both commercial-code setup and in-house code development.
   - Data analytics: added "Define metrics and requirements with stakeholders" (folded with ad-hoc stakeholder analysis would hide it; kept separate at 8%, taken from ad-hoc).
   - Actuarial: added "Model maintenance, conversion and controls" (5%).
   - Quant finance: kept as one blended field (research + model validation) as the brief specifies; the card notes that the two sub-roles differ sharply.
   - OR: solver tuning and heuristic design kept separate (they differ on CAP evidence); accountability kept as a 3% task.
4. **Prior-review figures corrected** (see §11): underwriter example, radiology, Frank et al. "weights shift", Yin et al. sign flip. These change citations only.

## 11. Verification addendum (2026-12-03)

| Prior claim | Status | Use in report |
|---|---|---|
| BLS direction right 77–86% | Verified (range across cycles) | As stated |
| ~60% of 2018 jobs in post-1940 titles | Verified (QJE 2024) | As stated |
| Tetlock: accuracy decays with horizon | Partial: rate varies by topic; geopolitics not jobs | Analogy only |
| METR doubling 3.6 months (Nov 2026) | Verified: 3.61 months (95% CI 2.08–4.94); frontier 50% horizons ≈39–40 h with CIs spanning 12 h to >1,000 h | Use with interval |
| Stanford DEL −19% for 22–25s | Verified; descriptive, WP | Pair with Warwick counter-finding |
| Warwick CAGE remote-work explanation | Verified; WP | Pair with Stanford |
| Humlum & Vestergaard: effects > 2% ruled out | Verified; paper retitled "Still Waters, Rapid Currents" (Mar 2026) | As stated |
| Underwriters 0.99 → +51% by 2025 | **Wrong as stated.** Coelli & Borland give no such figure. ITIF (2022): underwriters +16.4% 2013–2021. Frey–Osborne score added no explanatory power beyond routine-task categories | Use corrected figure |
| Frank et al. ≤ ~11% | Verified (best single R² = 0.107; FO 0.001; ensemble 29.8%); "weights shift" only partly supported | Corrected wording |
| Yin, Vu & Persico 3.6-fold, 57% | Verified; sign flip is county-level only | Corrected wording |
| Svanberg 23% | Verified; WP | As stated |
| Anthropic Mar 2026: 33% observed vs 94% feasible | Verified; company research | As stated, flag conflict of interest (Anthropic study) |
| Radiology record residencies 2025 | Partial: 1,451 radiology positions (+5.2%, "all-time high") per trade press citing NRMP | Corrected wording |
| Autor & Thompson clerk figures | Verified (computed from levels) | As stated |
| Gans & Goldfarb; Ide & Talamàs; Dell'Acqua 19 pp; Deming & Noray | Verified | As stated |
| MIT 2026 patent-lawyer experiment | Verified: Autor et al., NBER w35720 (Sep 2026), 133 lawyers; run and funded by Google | Flag industry funding |
| METR 2025 developer RCT 19% slower | Verified; Feb 2026 follow-up inconclusive (selection problems) | Use with follow-up caveat |
| Anthropic automation share drift | 27% → 39% → 32% directive automation (Claude.ai), then method change | Supports ADO as "shifting" |

## 12. Post-scoring log (no rule changes)
- 2026-12-03, after first robustness run: added **output-only diagnostics** to the analysis script (per-task flag probability, high-risk-share ranges, 5–95% DMS range alongside the pre-stated 10–90%). These do not alter flags, moat types or ranks.
- **Observation reported, not corrected:** because the flag is a conjunction (every gate must fail), symmetric ±1 score noise removes flags more often than it adds them, so Monte Carlo DMS medians sit above point estimates. The point estimate remains the primary metric as pre-stated; the report explains the skew.
- **Rule §10.2 applied** after the blind second pass (12 random tasks): ordinal α CAP 0.84, ECO 0.69, INS 0.76, DEM 0.42, STR 0.58, VER 0.49. DEM, STR and VER are below 0.667, so all their scores are perturbed as low confidence in the Monte Carlo. Point scores are unchanged. The second scorer rated moats higher on average (STR +0.5, DEM and VER +0.25), so first-pass flags are, if anything, over-called.
- The random sample happened to contain no OR, scientific-computing or actuarial tasks; reliability for those fields is untested.
- 2026-12-03, presentation fix (no score, flag or rank changed): removed the 5–95% durable-share ranges from the ranking chart and field cards. The pooled Monte Carlo distribution appears to mix rule variants whose field outputs are not durable shares (probabilistic chain, random-weight composite), which would explain ranges reaching ~100% and ML research's point estimate (33%) falling below its range (38–96%). This could not be confirmed, because the analysis script is not part of this example. Rank acceptability is comparable across variants and remains the uncertainty measure shown.
