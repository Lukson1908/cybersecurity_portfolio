# Cybersecurity Career & Project Roadmap

**Updated: 27 December 2026 | Owner: Lukasz Aleksandrowicz**

This employer-facing roadmap connects my cybersecurity education, practical learning and independent projects. It is a public summary, not a copy of private engineering tickets. My original concepts, architecture, requirements, project direction and approval responsibilities are distinct from AI-assisted code implementation.

## Status definitions

- **Completed** — a recorded educational achievement or a finished, defined portfolio milestone.
- **Merged** — an engineering change integrated into the source repository; this does not establish production verification.
- **Released** — merged, deployed and recorded as working in production for the stated scope; this is not a certification or proof of an absence of defects.
- **In progress / validation** — work is being implemented or reviewed; final acceptance is not claimed.
- **Planned** — a future objective, not an existing qualification or capability.

## 1. Career and education

| Priority | Milestone | Status | Date / target | Next evidence / outcome |
| --- | --- | --- | --- | --- |
| P0 | Trainee Cyber Essentials Assessor pathway | In progress | Initial pathway target 31 Jan 2027 | Study the five control areas; prepare an assessment example and seek supervised opportunities |
| P0 | NPA Cybersecurity — SCQF Level 6 | In progress | 2026–27; college timetable | Complete programme and retain assessment evidence |
| P1 | Cisco Python Essentials 1 | Completed | 10 Dec 2026 | [Credential](https://www.credly.com/badges/386b2bf0-d54e-44b8-9e30-7fd7a1d94005/public_url) |
| P1 | Networking Essentials | Completed college assessment | Dec 2026 (assessment) | Document a reproducible network diagnostic exercise |
| P1 | Linux Fundamentals | Completed college assessment | Dec 2026 (assessment) | Document a Linux hardening exercise |
| P1 | PowerShell scripting and automation | Planned | Start Jan; target 15 Mar 2027 | Build a small read-only system and security inventory script |
| P1 | Practical cybersecurity labs | Planned | Start Jan–Feb; target 31 Mar 2027 | Publish safe, reproducible exercises with findings and remediation |
| P1 | Responsible vulnerability disclosure and authorised practice | Planned | Target 31 Mar 2027 | Complete practice labs, review programme scope and prepare a reproducible sample report; no unauthorised testing |
| P2 | Advanced Entry education pathway | Planned | Jan–Mar 2027 | Verify eligibility and progression options with institutions |

**Scheduling note:** future dates are indicative personal targets, not guaranteed completion dates or confirmed institutional deadlines. Where only the month of a college assessment is recorded, no exact day is claimed. Early evidence milestones below are intended as checkpoints ahead of the existing project target dates. OPS Hub architecture documentation is targeted for 15 February 2027, and the Learnest technical case study for 28 February 2027. The public Guardian case study is already available.

## 2. Guardian — AI Code Protection

[Case study](projects/code_guardian.md) · [Workflow diagram](projects/code_guardian.md#security-workflow) · [Experimental benchmark series](projects/guardian-benchmarks.md) · [Public showcase](https://github.com/Lukson1908/guardian-showcase)

| Priority | Workstream | Status | Next evidence / outcome |
| --- | --- | --- | --- |
| P0 | Guardian 2.3.0: wider defect detection and faster checks | Released 23 Dec 2026 with a documented exception | Complete the open post-release correction; meet the two missed criteria in a later version |
| P0 | Security-rule coverage and regression prevention | In progress | Extend coverage and confirm it on a new unseen test set |
| P0 | CI/CD integrity and human approval governance | In progress / validation | Demonstrate that unapproved or unverified changes cannot be accepted in a controlled test |
| P0 | N+1 and resource-efficiency protection | In progress / validation; extension returned NO-GO at independent review on 24 Dec 2026 | Correct the review findings, repeat the review and confirm no loss of existing detection |
| P1 | Experimental benchmark series | Experiment 01 — CONDITIONAL GO (18 Dec); 2.3.0 release test — FAIL on two criteria (23 Dec) | Run the next version against a fresh corpus with unchanged acceptance criteria |
| P1 | Senior-engineering quality standards | In progress / validation | Demonstrate rule coverage and evidence-based semantic review; do not imply senior professional experience |
| P1 | Evidence-driven engineering and structured agent planning | In progress / validation | Validate planning contracts, risk checks, handoffs and acceptance criteria |
| P2 | Usable owner approval workflow | Planned | Evaluate a secure approval demonstration without exposing credentials or internal controls |
| P2 | Standalone product feasibility | Planned / deferred | Consider only after core controls are validated |

**Current overall status (24 Dec 2026):** Guardian 2.3.0 is released and in use in the OPS Hub development workflow. In its release test it identified 24 of 60 unseen defects, compared with 8 for the previous version, but missed 36 and did not meet two acceptance criteria. I approved it under an exception limited to this version. Next target: publish a reproducible synthetic demonstration in Q1 2027, subject to evidence. Private test reports and security details remain private.

## 3. OPS Hub — Secure Business Automation

[Case study](projects/ops-hub.md) · [Delivery workflow diagram](projects/ops-hub.md#delivery-workflow) · [Public showcase](https://github.com/Lukson1908/ops-hub-showcase)

| Priority | Workstream | Status | Next evidence / outcome |
| --- | --- | --- | --- |
| P0 | Dependency and supply-chain remediation | Merged milestones; latest 22 Dec 2026 | Prepare a sanitised dependency-audit case study; verify current evidence separately |
| P0 | Third-party API data integrity | Merged milestone; follow-on safeguards in validation | Demonstrate safe partial updates, explicit confirmation and regression prevention using synthetic data |
| P1 | AI agent governance and read-only analysis | In progress / validation | Document least-privilege principles, human oversight and evidence-based change review |
| P1 | Requirements traceability | Audit completed 24 Dec 2026; follow-up open | Close the recorded gaps and describe the method in a sanitised example |
| P1 | Authorisation, resource efficiency and observability | In progress; selected dashboard improvements verified in production on 8 Dec 2026 | Publish a synthetic benchmark and describe its limitations |
| P1 | Server-side performance and policy-integrity regression protection | Scoped production measurement recorded 26 Dec 2026; follow-up test and evidence change merged; wider validation open | Collect larger comparable samples, evaluate p95 and post-inactivity behaviour, verify outstanding functional checks and decision equivalence where appropriate, and complete final evidence review |
| P1 | Data provenance and policy compliance | In progress / validation | Show how provenance, consent and publication eligibility are kept distinct |
| P1 | Risk assessment and engineering audit | In progress / validation | Produce a high-level risk register and evidence-to-decision example |
| P1 | Resilience, backup and recovery | Planned / open workstream | Demonstrate recovery objectives and a safe restore exercise |
| P2 | Operational automation reliability | In progress; controlled content updates verified in production on 24 Dec 2026 | Document bounded retries, safe failure handling and quality checks |
| P2 | Owner notification of AI actions and expenses | Planned | Define notification content and demonstrate it with synthetic data |
| P2 | Secure interface and user workflows | In progress / validation | Describe design controls and distinguish prototypes from deployed functionality |

Individual merged changes do not establish that the whole platform or security framework is production-verified.

## 4. Learnest — AI Learning Application

[Public showcase](https://github.com/Lukson1908/Learnest)

| Priority | Workstream | Status | Next evidence / outcome |
| --- | --- | --- | --- |
| P2 | Secure AI learning application | In progress | Maintain the public overview and distinguish design from implementation |
| P2 | Privacy and education integrations | Planned portfolio evidence | Document a high-level data-flow diagram and privacy considerations |

## 5. Portfolio evidence and review

- [x] Publish a sanitised summary of historical engineering test results and confirmed production deployment records: [Verified Engineering Evidence](README.md#verified-engineering-evidence).

- [ ] Publish a small synthetic Cyber Essentials assessment covering the five technical control areas.
- [ ] Publish a networking or Linux lab with personally reproducible commands and results.
- [x] Publish the sanitised results of [Guardian Experiment 01](projects/guardian-benchmarks.md#experiment-01--comparative-code-review-benchmark); CONDITIONAL GO, further validation required.
- [x] Publish the sanitised results of the [Guardian 2.3.0 release test](projects/guardian-benchmarks.md#23-december-2026--guardian-230-release-test), including its failed criteria.
- [x] Publish high-level workflow diagrams for [Guardian](projects/code_guardian.md#security-workflow) and [OPS Hub](projects/ops-hub.md#delivery-workflow).
- [ ] Publish a follow-up Guardian control demonstration or benchmark using a new synthetic corpus and documented negative tests.
- [x] Publish the sanitised [OPS Hub production performance and policy-integrity case study](projects/ops-hub.md#production-performance-and-policy-integrity-case-study), including role attribution, sample sizes, measurement limitations and follow-up criteria.
- [ ] Publish an OPS Hub API-integrity case study using synthetic data.
- [ ] Publish a dependency-remediation case study with a sanitised before/after example.
- [ ] Add PowerShell security automation evidence after completing the exercise.
- [ ] Link verified evidence from the public case studies and professional profile.

Before changing a status, verify the latest authoritative record. Separate local tests, independent review, merge and production verification. Do not publish private issue links, source code, vulnerabilities, credentials, customer data, internal logs or operational configurations. Never present AI-generated implementation as personally authored code or planned learning as a completed qualification.

### Proposed evidence delivery schedule — Q1 2027

| Target | Deliverable | Completion criterion |
| --- | --- | --- |
| January | Cyber Essentials sample assessment | Five technical control areas, evidence checklist and an example remediation plan, clearly labelled as a learning exercise |
| January | Networking or Linux lab | Reproducible commands, expected and observed results, and a concise write-up |
| January–February | PowerShell automation | Read-only inventory script demonstrated on an authorised lab environment |
| January–February | OPS Hub performance and policy-integrity follow-up | Collect a larger representative sample; distinguish warm and post-inactivity measurements, report p95 only when supported, verify outstanding functional and policy-integrity evidence, and record a scoped acceptance decision |
| February | Application security practice | Authorised training lab write-up with evidence and remediation; no third-party systems outside approved scope |
| February–March | Guardian follow-up benchmark | New unseen test set and unchanged criteria; review methodology, limitations and negative controls; distinguish reported and independently verified results |

## 6. Security activity and progress log

A dated, sanitised record of security and engineering assurance activities. It records documented findings, responses, remediation and verification milestones without disclosing vulnerability details. Dates refer to documented milestones, not necessarily the original date of detection.

| Date (UTC) | Project | Activity | Recorded outcome |
| --- | --- | --- | --- |
| December 2026 | Education | Networking Essentials and Linux college assessments passed. | College assessments; separate certification badges are not claimed. |
| 10 December 2026 | Education | Cisco Python Essentials 1 completed. | [Public credential](https://www.credly.com/badges/386b2bf0-d54e-44b8-9e30-7fd7a1d94005/public_url); completion date from learning record. |
| 13 December 2026 | OPS Hub | An issue was identified, investigated and a corrective change prepared. | Remediation and regression testing recorded. |
| 14 December 2026 | OPS Hub | Corrective change integrated. | Merged; production verification not established by this entry. |
| 15 December 2026 | Portfolio | Public portfolio repository created. | [Portfolio repository](https://github.com/Lukson1908/cybersecurity_portfolio). |
| 17 December 2026 | OPS Hub | Security findings identified through routine checks; corrective updates applied and checked. | Merged; local verification recorded. |
| 17 December 2026 | Guardian | Protective controls reviewed and improved. | Local validation recorded; final acceptance pending. |
| 18 December 2026 | Guardian | Engineering assurance milestone integrated; development and review continue. | Merge confirmed; corresponding OPS Hub production deployment READY in Vercel. Full enforcement and final acceptance not established. |
| 18 December 2026 | Guardian | Controlled synthetic code-review benchmark conducted and reviewed. | Seven incremental blocking-severity findings and three advisory findings recorded; CONDITIONAL GO. [Experiment 01](projects/guardian-benchmarks.md) |
| 21 December 2026 | Guardian | Candidate 2.3.0 submitted for independent review; internal follow-up benchmark results reported. | Candidate NO-GO for merge and production; [provisional evidence](projects/guardian-benchmarks.md#21-december-2026--candidate-follow-up-status). |
| 22 December 2026 | OPS Hub | A high-severity advisory in a third-party dependency was detected by the routine audit and the dependency updated. | Merged; the production dependency audit then reported no known vulnerabilities. |
| 23 December 2026 | Guardian | Version 2.3.0 tested on unseen data, corrected, independently reviewed with AI assistance and released. | Merged and deployed; test FAIL on two criteria, released under a documented owner exception. [Results](projects/guardian-benchmarks.md#23-december-2026--guardian-230-release-test) |
| 24 December 2026 | Guardian | Extension of N+1 protection independently reviewed. | NO-GO; not merged, corrections in progress. |
| 24 December 2026 | OPS Hub | Requirements-traceability audit of 140 open or unmerged pull requests. | Audit completed; no pull request lost in full, follow-up items open. |
| 26 December 2026 | OPS Hub | Targeted server-side optimisation measured against earlier production telemetry. | Main list median function duration 5.789 s → 2.195 s (7/6 observations); mean CPU time 4.649 s → 1.050 s. Small samples; no reliable p95 or full browser-load claim. |
| 26 December 2026 | OPS Hub | Follow-up regression test and evidence review; initial deployment-attribution discrepancy corrected. | 13/13 selected mutations detected; 1,107 targeted tests passed, 1 skipped; repeat scoped AI-assisted review passed and subsequent CI succeeded. Follow-up merged; the wider programme remains open. |

**Reporting standard:** record the date of each confirmed milestone, the project, a general activity description and its evidence-based status. Where known, distinguish detection, response, correction, local verification, integration and production verification. Do not invent dates or imply an incident, breach or successful remediation where evidence does not establish one. Keep all sensitive findings, technical details and internal references in private records. The project owner directs and approves work; AI-assisted implementation and review contributions are acknowledged separately.

The private engineering tracker remains the source of detailed OPS Hub and Guardian execution tasks. This roadmap is the single public career-level summary and should be updated rather than duplicated.
