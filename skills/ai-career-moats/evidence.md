# Evidence base: build on this, don't redo it

Compiled and checked in December 2026. Every figure you cite in a report must be re-checked against its original source and logged in framework §11. Newer evidence takes precedence.

## Predictability

- **Directions can be forecast; specific jobs, magnitudes and timing cannot.**
  - US BLS 10-year projections get growth vs decline right for occupational groups 77–86% of the time, but on magnitudes they barely beat a naive constant-share model ([BLS evaluation](https://www.bls.gov/emp/evaluations/2014-2024-occupational.htm)).
  - About 60% of 2018 US jobs had titles that did not exist in 1940 ([Autor et al., QJE 2024](https://news.mit.edu/2024/most-work-is-new-work-us-census-data-shows-0401)).
  - Forecast accuracy decays with horizon. The rate varies by topic, and the evidence comes from geopolitics, not jobs, so use it as an analogy only ([Tetlock et al. 2024](https://ideas.repec.org/a/wly/fufsci/v6y2024i1ne157.html)).
- **AI capability has arrived faster than forecast; labour-market effects have come slower and in different places.**
  - METR task-horizon doubling time: 3.61 months (95% CI 2.08–4.94) as of Nov 2026. Frontier 50% horizons are about 39–40 h, with very wide CIs ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)).
  - The clearest labour effect is on **entry-level hiring**. US workers aged 22–25 in the most AI-exposed jobs are about 19% below their counterfactual path. The gap comes from reduced hiring rather than layoffs, and is concentrated where AI automates rather than augments (descriptive working paper; [Stanford DEL](https://digitaleconomy.stanford.edu/news/canariesaug26/)).
  - Contested: Warwick attributes much of the early-career decline to remote work (working paper; [Warwick CAGE](https://warwick.ac.uk/fac/soc/economics/research/centres/cage/news/17-06-26-new_research_shows_that_remote_work_not_ai_is_linked_to_declining_early_career_hiring/)). Always pair the two.
  - Danish administrative data rule out economy-wide earnings or hours effects above about 2% ([Humlum & Vestergaard, "Still Waters, Rapid Currents", NBER w33777](https://www.nber.org/papers/w33777)).

## No validated combined score exists

- **Frey–Osborne** rated insurance underwriters 0.99 automatable in 2013. Underwriter employment grew 16.4% from 2013 to 2021 (ITIF, 30 Sep 2022), and the score added no explanatory power beyond routine-task categories ([Coelli & Borland](https://melbourneinstitute.unimelb.edu.au/publications/working-papers/search/result?paper=3197111)).
- **Out-of-sample test:** the best single AI-exposure measure explains about 11% of the variation in unemployment risk (R² 0.107; Frey–Osborne 0.001). An ensemble reaches about 30% ([Frank, Ahn & Moro 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11983276/)).
- **LLM-rated exposure scores are unstable.** Three frontier models applying the same rubric diverged 3.6-fold in mean exposure and agreed as little as 57% of the time. Regression signs flipped at county level ([Yin, Vu & Persico, NBER w35110](https://www.nber.org/papers/w35110)). **An LLM scoring tasks is exactly the failure mode the framework is built to guard against.**
- **Capability is not displacement:**
  - Only 23% of wages in AI-exposed computer-vision tasks were cost-effective to automate (working paper; [Svanberg et al.](https://futuretech.mit.edu/publication/beyond-ai-exposure-which-tasks-are-cost-effective-to-automate-with-computer-vision)).
  - Theoretical exposure alone showed no correlation with BLS projected growth. Observed use covered 33% of computer and maths tasks, against 94% judged feasible. This is company research, so flag the conflict of interest ([Anthropic, Mar 2026](https://www.anthropic.com/research/labor-market-impacts)).
  - Radiology offered 1,451 residency positions in 2025 (+5.2%), described as an all-time high in trade press citing the NRMP, despite capable AI.

## Rules that held across past technology transitions

1. Analyse tasks, not occupations.
2. Demand elasticity decides whether automation adds jobs or cuts them ([Bessen](https://cepr.org/voxeu/columns/automation-and-jobs-when-technology-boosts-employment)).
3. Adjustment shows up first in hiring and in task change within jobs.
4. New work appears where technology augments.
5. General foundations plus transferable skills reduce individual risk.

## Theory refinements

- **Autor & Thompson:** does automation remove the inexpert or the expert part of a job? Accounting clerks lost routine tasks: employment fell 32% and the remaining work became better paid. Inventory clerks lost expert tasks: wages fell 13% and employment rose 175% ([NBER w33941](https://www.nber.org/papers/w33941)).
- **Gans & Goldfarb, "O-Ring Automation":** when task qualities multiply, partial automation can raise the value of the remaining human bottleneck tasks, and linear exposure indices overstate displacement ([NBER w34639](https://ideas.repec.org/p/nbr/nberwo/34639.html)).
- **Ide & Talamàs:** copilot-style AI helps novices most; autonomous AI favours top experts ([JPE 2025](https://arxiv.org/abs/2312.05481)).
- **Jagged frontier:** consultants using GPT-4 on a task outside its competence were 19 points less likely to be correct ([Dell'Acqua et al.](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)).
- **Expert slowdown:** in METR's 2025 RCT, experienced developers were 19% slower with AI. A Feb 2026 follow-up was inconclusive because of selection problems ([METR](https://metr.org/blog/2026-02-24-uplift-update)).
- **Junior skill formation:** patent lawyers who drafted with AI performed no better than controls on a later unassisted task; seniors kept their gains (Autor et al., NBER w35720, Sep 2026; 133 lawyers; run and funded by Google).
- **Skill depreciation:** the applied-STEM wage premium falls from 44% at age 24 to 14% by 35 ([Deming & Noray](https://www.nber.org/papers/w25065.pdf)).
- **Textbook knowledge is not where the moats are.** AI solves it routinely, so human value lies in how the knowledge is used in tasks.

## Heuristics, graded

| Status | Heuristics |
|---|---|
| Robust | Demand elasticity/Jevons; task-level analysis; general vs specific human capital; transferability/skill adjacency |
| Strong but shifting | Automation vs augmentation split (usage drifts); physical work in unstructured settings (robotics is the wildcard); Autor–Thompson expertise direction (untested for generative AI) |
| Theory-led | O-ring bottleneck; prediction vs judgment; autonomy hierarchy; Baumol/income elasticity |
| Weakened | Social skills (hold only for in-person, high-trust work); tacit knowledge (erodes where it leaves digital traces) |
| Timing, not endpoint | Liability, licensing and accountability; cost-effectiveness |
| Weak | "Routine = at risk" (inverted for cognitive work); raw exposure scores; human-made premium (niche size unknown) |
| Folklore or opinion | Lindy effect; "2.5-year skill half-life"; WEF skill lists and practitioner frameworks |

Existing combined systems and what to borrow from them: see framework §8.
