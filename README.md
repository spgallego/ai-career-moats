<div align="center">

# AI Career Moats

**Which parts of your career keep human value as AI advances?**<br>
A Claude Code skill that researches it from public evidence, for your background, and writes you a short report.

[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-D97757)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.1-lightgrey)](.claude-plugin/plugin.json)

<img src="https://raw.githubusercontent.com/spgallego/ai-career-moats/assets/example/applied-maths/1_ranking.png" alt="Share of working time behind durable human moats, by field" width="760">

<sub>Example: seven applied-maths fields, compared for a maths-and-physics background · <a href="https://github.com/spgallego/ai-career-moats/blob/assets/example/applied-maths/report.pdf">full report (PDF)</a> · <a href="https://github.com/spgallego/ai-career-moats/blob/assets/example/applied-maths/scores.csv">scores (CSV)</a></sub>

</div>

---

## Why

Forecasts of which jobs AI will take have a poor track record. In 2013, insurance underwriters were rated 99% automatable, yet the occupation grew 16% over the next eight years.

This skill asks a narrower question, one the evidence can actually answer: **in the careers you are weighing, which tasks still need a human today, and what keeps them there?**

## What you get

A 4–5 page report (HTML + PDF) with:

- **A ranking** of your options by the share of working time behind durable moats, with how stable each rank is.
- **A task heatmap**: every task scored on seven factors, each score backed by a source and an A–E evidence grade.
- **Field cards** saying what to invest in, what to delegate to AI, one signal to watch, and what would change the picture.
- **A robustness check** showing which comparisons hold across 20,000 perturbed scorings and which don't.
- **A decision note** written for your background and priorities.

<div align="center">
<img src="https://raw.githubusercontent.com/spgallego/ai-career-moats/assets/example/applied-maths/2_heatmap.png" alt="Task heatmap: 57 tasks scored on seven factors" width="560">
</div>

## Install

**As a plugin** (recommended):

```
/plugin marketplace add spgallego/ai-career-moats
/plugin install ai-career-moats@ai-career-moats
```

**Or as a plain skill:** copy `skills/ai-career-moats/` into `~/.claude/skills/`.

Then ask Claude Code: *"Run an AI career moat review for me."*

## How it works

| Step | What happens |
|:--|:--|
| **1 · Intake** | Eight questions in one message: background, the careers you're weighing, your decision, region, stage, priorities. You confirm a one-paragraph brief, and it asks nothing after that. |
| **2 · Freeze** | It breaks each career into tasks with time shares, then fixes the scoring rules *before* scoring anything. |
| **3 · Research** | AI capability is scored first. Then it researches regulation, demand, economics and adoption independently. |
| **4 · Score** | Tasks are flagged by fixed AND-rules, not a weighted score. A blind second pass measures how far the scores can be trusted. |
| **5 · Report** | It writes the report, gives it a separate design pass, renders the PDF and checks it. |

<details>
<summary><b>The seven factors</b></summary>
<br>

| Code | Asks |
|:--|:--|
| **CAP** | How much of the task can AI do to an acceptable standard today? |
| **ECO** | Is automating it actually cheaper, after integration and oversight? |
| **INS** | Does a law or contract require a named human, per output? |
| **DEM** | If it gets cheaper, does demand grow *with a human still per unit*? |
| **STR** | Is the bottleneck human context, trust, negotiation or accountability? |
| **VER** | Are errors costly, and is checking AI's work about as hard as doing it? |
| **ADO** | How fast is the sector adopting AI? (timing only) |

A task is **high-risk** only if AI can do it, automating it pays, and every human moat is weak. Full definitions, anchors and rules are in [`framework.md`](skills/ai-career-moats/framework.md).

</details>

## Read it as a map, not a forecast

The scores are evidence-anchored judgements made by an LLM, and the report shows how reliable they are. In the example run, a blind second pass agreed closely on what AI can do but much less on what protects humans. That makes this a map of where human value sits today and why, not a prediction of employment.

## Repository

```
.claude-plugin/          plugin and marketplace manifests
skills/ai-career-moats/
  SKILL.md               the procedure
  framework.md           factors, anchors, rules, robustness, safeguards
  evidence.md            prior research the run builds on (checked Dec 2026)
  report-template.md     reference design for the report
example/applied-maths/   a finished run: framework logs (report, charts and scores on the assets branch)
```

## License

[MIT](LICENSE)
