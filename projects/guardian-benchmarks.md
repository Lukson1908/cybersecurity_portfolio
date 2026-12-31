# Guardian — Experimental Benchmark Series

I use this page to record individual controlled experiments in the development of Guardian, an AI-assisted code governance and software assurance project. Results are specific to each test, not a general security effectiveness rating or proof of production readiness.

## Experiment 01 — Comparative code-review benchmark

**Date:** 18 December 2026  
**Engine:** Guardian 2.1.0, unmodified  
**Experimental outcome:** CONDITIONAL GO — demonstrated incremental detection value; broader validation required.

### Objective and method

Measure the additional findings contributed by Guardian when used alongside an existing TypeScript quality-checking pipeline. An AI-assisted evaluator prepared a synthetic railway booking module containing 24 deliberately seeded defects and six clean controls. Expected outcomes and corrections were recorded before execution.

- **A — Baseline:** strict TypeScript, project ESLint, targeted Vitest tests and Prettier.
- **B — Combined:** the same baseline checks plus Guardian's original command-line engine.
- Each configuration was assessed twice on defective input (RED) and twice after prepared corrections (GREEN), with consistent results. Overlapping detections were counted once.

### Observed results

| Experimental metric | A — Baseline | B — Combined |
| --- | ---: | ---: |
| Seeded defects identified | 5/24 (20.8%) | 15/24 (62.5%) |
| Defects with blocking-severity findings | 5/24 | 12/24 |
| Defects not identified | 19/24 | 9/24 |
| Clean controls flagged | 0/6 | 0/6 |
| Corrected input (GREEN) | PASS twice | PASS twice |
| Mean RED elapsed time | 15.82 s | 22.88 s |

**Incremental contribution:** seven additional blocking-severity findings and three additional advisory findings. The combined pipeline recorded three times as many distinct defect detections under the specified scoring method. The additional mean RED elapsed time was 7.07 seconds (+44.7%).

Both pipelines rejected the defective input; Guardian's measured contribution was broader detection within the review, not seven separately prevented merges. No live or production systems were tested.

### Interpretation and limitations

The experiment met its predefined partial-value criterion but fell short of the full experimental acceptance threshold of 75% combined detection. It therefore received a CONDITIONAL GO, not full acceptance. Counting an additional non-failing signal already present in baseline output would raise its detection count to 6/24 and reduce the incremental detection count from ten to nine. The seven additional blocking-severity findings remain the core result.

This was a small synthetic, internally evaluated experiment. The evaluator knew the rules, the baseline included a Guardian-derived lint rule, and corrections were prepared before execution; no autonomous repair capability was tested. Six clean controls do not establish a general false-positive rate, and two runs per state do not establish stable performance. No external blind validation, full CI enforcement or comparative AI-agent evaluation was performed.

### Evidence and attribution

The dated private engineering report and associated GitHub records document the tested revision, methodology, results and repeatability procedure. The evaluator reports retaining raw outputs and integrity manifests privately. The public summary has been cross-checked against the dated report, but the raw archive has not been independently verified for this publication and is not publicly available. It is not an external audit or certification.

I originated Guardian, defined its architecture, requirements and experimental acceptance criteria, supervise all development and make all project decisions. AI agents write code and execute tests, including the experimental evaluations and reporting under my direction; Guardian supplied the additional diagnostics. I review the evidence and retain final acceptance authority. I do not claim personal authorship of the AI-generated code or personal execution of the AI-run experiments.

## 21 December 2026 — Candidate follow-up status

> **Historical entry.** It records the position on 21 December 2026. Version 2.3.0 was later revised, retested and released; see the [release test of 23 December 2026](#23-december-2026--guardian-230-release-test).

Guardian 2.3.0 was submitted for independent acceptance review. The candidate engineering report records a separate internal synthetic benchmark with a baseline of 12/60 and a candidate result of 29/60 (an increase of 17 detections, or 28.3 percentage points). It reports 31/60 missed defects and 0/60 false blocks under its reported scoring. These figures were checked against the dated submission record; the raw benchmark archive and scoring have not been independently audited for publication.

**Status on 21 December 2026: NO-GO for merge and production.** This is provisional candidate evidence, not an accepted second experiment, a production result or an external security certification. The corpus differs from Experiment 01; its counts must not be combined with or treated as a direct version-to-version comparison against Experiment 01. Further review of methodology, coverage and negative controls is required.

## 23 December 2026 — Guardian 2.3.0 release test

**Test outcome:** FAIL — two of the acceptance criteria were not met.  
**Release decision:** approved by the project owner under a documented exception limited to those two criteria and this version.

### Method

A separate AI agent, without access to the repository, the tool or earlier test sets, prepared 60 new synthetic code pairs. Each pair contained a defective and a correct variant: 36 concurrency, 12 repeated input/output (N+1) and 12 silent-failure cases. The tool and scoring rules were frozen before the set was opened, and the set was used once.

### Results

| Measure | 2.2.0 | 2.3.0 | Required | Result |
| --- | ---: | ---: | ---: | --- |
| Defects identified, including one rule that requests review | 8/60 | 24/60 | at least +6 | PASS |
| Defects identified by blocking or warning findings only | 8/60 | 16/60 | — | Reported |
| Precision of new blocking and warning alerts | — | 17/28 (60.7%) | at least 90% | **FAIL** |
| Correct variants blocked | 14 | 4 | 0 | **FAIL** |
| Earlier detections lost | — | 0 | 0 | PASS |

Version 2.3.0 did not identify 36 of the 60 defects. An earlier attempt on a different unseen set on 22 December 2026 also failed, with 22 of 60 defects identified.

### Why it was released

I approved version 2.3.0 because it identified more defects than the version already in use, blocked fewer correct examples and lost no earlier detection. My exception did not change the test result or the criteria for later versions. After the test, further corrections were made and reviewed; results on the same set after those corrections are regression checks, not a new blind test.

The release followed 9,050 passing automated tests (62 skipped, none failed), an AI-assisted review by a different AI system from the one that wrote the code, and my approval.

### Limitations

The test is small, synthetic and internal. Some defect types are represented by only 12 pairs. It must not be combined with Experiment 01 or the 21 December candidate figures, which used different sets and scoring. The review was not an external professional audit. The figures were checked against the private engineering report; the raw archive is not public.

## Reported validation snapshot — 31 December 2026

A separate executor-reported mutation campaign and regression snapshot is documented in the [Guardian case study](code_guardian.md#reported-validation-snapshot--31-december-2026). It reports 1,608/1,608 tested mutations detected, with independent archive verification pending. It is not a new unseen-corpus experiment or a replacement for the 23 December acceptance result.

### Next experiment — planned for Q1 2027

I plan to evaluate further changes against a new test set. The January case-study review is a checkpoint, not a promised release date.

- Evaluate a further, previously unseen synthetic test corpus with a broader range of defects and clean controls.
- Define scoring and acceptance criteria before running the experiment.
- Compare the same baseline and Guardian-enabled pipeline, preserving Experiment 01 as the historical reference.
- Increase repeat counts and, where feasible, arrange independent evaluation.

No result on this page is an external certification or a general measure of effectiveness.

[Guardian project case study](code_guardian.md) · [Career roadmap](../ROADMAP.md) · [Public Guardian showcase](https://github.com/Lukson1908/guardian-showcase)
