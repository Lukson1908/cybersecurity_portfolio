# Guardian — Experimental Benchmark Series

This page records individual controlled experiments in the development of Guardian, an AI-assisted code governance and software assurance project. Results are specific to each test, not a general security effectiveness rating or proof of production readiness.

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

**Lukasz Aleksandrowicz:** original project concept, architecture, requirements, development direction and approval responsibilities. Implementation and experimental execution were AI-assisted; Guardian supplied the additional diagnostics.

## 21 December 2026 — Candidate follow-up status

Guardian 2.3.0 was submitted for independent acceptance review. The candidate engineering report records a separate internal synthetic benchmark with a baseline of 12/60 and a candidate result of 29/60 (an increase of 17 detections, or 28.3 percentage points). It reports 31/60 missed defects and 0/60 false blocks under its reported scoring. These figures were checked against the dated submission record; the raw benchmark archive and scoring have not been independently audited for publication.

**Status: NO-GO for merge and production.** This is provisional candidate evidence, not an accepted second experiment, a production result or an external security certification. The corpus differs from Experiment 01; its counts must not be combined with or treated as a direct version-to-version comparison against Experiment 01. Further review of methodology, coverage and negative controls is required.

### Next experiment — planned

- Evaluate a new, previously unseen synthetic test corpus with a broader range of defects and clean controls.
- Define scoring and acceptance criteria before running the experiment.
- Compare the same baseline and Guardian-enabled pipeline, preserving Experiment 01 as the historical reference.
- Increase repeat counts and, where feasible, arrange independent evaluation.

No final independently accepted follow-up result is claimed yet.

[Guardian project case study](code_guardian.md) · [Career roadmap](../ROADMAP.md) · [Public Guardian showcase](https://github.com/Lukson1908/guardian-showcase)
