---
name: ai-career-moats
license: MIT
description: "Use when someone wants to know which careers, fields or job tasks keep durable human value as AI advances, for their own background - for example choosing between career paths, degrees or job offers given AI risk, asking whether a field is AI-proof, or wanting a human-moat or AI-exposure review of specific jobs."
---

# AI career moats

Builds an evidence-graded, one-shot review of which tasks in a person's candidate careers keep durable human value as AI advances. The output is a short HTML + PDF report. It shows where durable work sits today and why. It does not forecast employment.

Supporting files in this folder:
- `framework.md`: the scoring framework (factors, anchors, flag rule, ranking, robustness, safeguards). Reuse it as-is.
- `evidence.md`: what prior research already established. Build on it; don't redo it.
- `report-template.html`: a finished example report. It is the reference for structure and visual design.

## Step 1: Intake (ask everything now, before any research)

Ask all of these in **one message**. Explain that the review then runs end to end with no further questions, which is why it asks for everything up front.

1. **Background:** degrees and subjects, strongest skills, years and type of work experience, current role.
2. **Options:** the 3–6 careers or fields to compare. If they are unsure, they can say "suggest", and you propose options in your confirmation.
3. **Decision:** what they are deciding (degree, first job, a switch, a specialisation) and by when.
4. **Location:** country or region where they want to work. This sets the regulation and labour data used.
5. **Career stage:** student, early-career, mid-career or senior.
6. **Priorities and constraints:** what they would trade off (pay, stability, location, meaning, risk), and anything ruled out.
7. **Control field:** a field expected to be highly exposed, used to calibrate the scale. The default is data analytics/reporting. They can name another or leave it.
8. **Report:** language, and whether it is for themselves only or will be shared (if shared, keep personal details out of it).

Then send back a **confirmation brief**: a short paragraph restating the person, the decision, the fields (including any you propose and the control), and the region. Ask for a single "go" or corrections. **After "go", ask nothing more.** When something is ambiguous, make a reasonable assumption, record it in the report's method section, and continue.

## Step 2: Set up the run folder

Create `career_moats/` in the working directory. Everything goes there:

```
career_moats/
  brief.md            # the confirmed intake
  notes/framework.md  # copy of framework.md; fill §9 before scoring
  notes/cap_pass.csv  # capability scores, saved before moat research is scored
  research/           # graded evidence dossiers, one file per topic
  scores.csv
  analysis.py         # flags, ranking, Monte Carlo
  <title>.html / .pdf
```

## Step 3: Hard requirements

- **No evaluation harness.** Do not run AI models on tasks. AI capability comes from the best public evidence found through web research.
- **Evidence, not sentiment.** Bullish or bearish commentary is not evidence. Sentiment may be used **only** for crowding (CRW).
- **Research non-capability factors independently of capability:** sign-off and liability, demand elasticity (Jevons), regulation, adoption.
- **Flags and a ranking.** Each task gets a high-risk flag or not, and fields are ranked. Both are computed by script from the frozen rules.
- **One-shot.** This is not a monitoring system.

Use parallel research agents for the web research if your environment supports them.

## Step 4: Phase A, freeze the run

1. Read `evidence.md` and `framework.md`.
2. For each field, draft 6–10 representative tasks with their share of working time (O*NET, job ads, practitioner sources; shares sum to 100 per field). Add a field only if the evidence shows a clearly relevant path is missing for this person.
3. Fill framework §9 (freeze record) and log task-list changes in §10. **Freeze before scoring any task**, so the rules cannot drift toward the results.

## Step 5: Phase B, research and score

1. **Capability first.** Research CAP for all tasks, score it, and save `notes/cap_pass.csv` before scoring any moat factor.
2. Research the other factors: economics, institutions/regulation in the person's region, demand and labour data, task case studies, adoption, and the field-level CRW, TRN and LAD.
3. Write `scores.csv`, one row per task: field, task, time share, and for each factor its score, evidence grade, confidence and a short source tag pointing to a dossier entry. Then add the overall confidence, flag, moat type, decay class, durable and at-risk-later columns. "Unknown" is allowed if you give the reason.
4. Write `analysis.py` to apply framework §4–6 mechanically: interaction checks, flags, moat types, durable-moat share, and SMAA robustness over 20,000 draws with all rule variants.
5. Run the blind second pass from framework §7.5 and apply its α rule.

## Step 6: Phase C, the report

Follow the structure and visual style of `report-template.html`, and replace all of its content.
- **Page 1, the answer:** a title that states the conclusion, the ranking chart with rank stability (mean rank, top-2 share) beside it; if you add a range around a share, it must contain its point estimate, or explain why it does not, 3–5 key findings, a decision note written for this person's background and priorities, and one line on confidence.
- **Task heatmap:** scores 0–3 printed in cells, evidence grades as superscripts, markers for flags and low-confidence scores, and a plain-language legend.
- **Field cards:** durable and high-risk shares, moat types and decay, crowding/transfer/ladder, "invest in", "delegate", one indicator to watch, one "what would change this".
- **Robustness:** a rank-acceptability table, the rule variants, and which comparisons are robust and which fragile.
- **Method and limits:** one line per factor, the rules, the evidence-grade mix, reliability, honest limitations and assumptions. Then the sources.

Format and readability rules:
- **File:** one self-contained HTML (inline CSS and SVG, no external scripts, fonts or CDNs), with A4 print styles. Render the PDF with a headless browser.
- **Length:** about 4–5 A4 pages of main body, plus a sources appendix. If it runs long, cut text before charts.
- **Writing:** plain language. Every chart title states its takeaway. Body text at least 10.5 pt. No hype or repetition.
- **Charts:** colour-blind-safe colours that stay legible in greyscale. Numbers printed on or beside marks.

## Step 7: Evidence rules

- **Grades:** A = direct measurement (benchmarks, observed usage; regulatory text counts as A) · B = labour-market outcomes · C = field experiments and case studies · D = practitioner reports and reasoned inference · E = sentiment (crowding only).
- **Sourcing:** date every figure, prefer the newest evidence, cite original sources rather than mirrors, flag working papers and industry-funded studies, and flag figures you could not verify (never round or drop them silently).
- **Traps:** folklore numbers; treating capability as job loss; over-reading one study (pair the Stanford entry-level result with Warwick).

## Step 8: Design pass and finish

1. Hand the finished HTML to a separate agent whose only job is visual design. If no agent tool exists, do it yourself as a distinct pass.
   - **Must not change:** any number, score, ranking, finding, source or meaning.
   - **Must keep:** the file self-contained, the colours colour-blind-safe and greyscale-legible, text at least 10.5 pt, and the page budget.
2. Re-render the PDF and inspect the page images. Fix overflow, clipping, badly split tables and widowed headings, and repeat until the render is clean.
3. **Done when:** the framework was frozen before scoring; every score has a source and grade; flags and ranks come from the script; robustness has been computed; the report is within budget and renders cleanly.
4. **Closing message, 3–5 sentences:** the answer, the confidence, and where the files are.
