# Cybersecurity Career & Project Roadmap

**Updated: 31 December 2026 | Owner: Lukasz Aleksandrowicz**

This employer-facing roadmap connects my cybersecurity education, practical learning and independent projects. It is a public summary, not a copy of private engineering tickets. I am the originator, system designer and project owner of my own projects. I define their concepts, objectives, architecture, requirements, security standards and acceptance criteria, supervise the development process and make all project decisions. I use AI agents as technical execution tools to write code and run tests, including the associated technical verification and reporting. I review the results and retain final authority over changes, acceptance and deployment. I do not claim to have personally written AI-generated code or to have performed tests executed by AI.

## Project directory and checkpoints

| Project | Public showcase created (UTC) | Latest documented milestone | Next portfolio checkpoint |
| --- | --- | --- | --- |
| Cybersecurity Portfolio | 15 Dec 2026 | Documentation refreshed 30 Dec 2026 | Ongoing; review after each verified milestone |
| Guardian | 15 Dec 2026 | Version 2.3.0 released with an exception, 23 Dec 2026 | 15 Jan 2027: review the existing case study and plan the next synthetic demonstration |
| OPS Hub | 15 Dec 2026 | Scoped performance evidence, 26 Dec 2026 | 15 Feb 2027: sanitised architecture documentation |
| Sequential Thinking 2 | No separate public showcase; case study in this portfolio | Latest separate AI-assisted acceptance review: FAIL / NO-GO, 29 Dec 2026 | Next checkpoint: corrective work and repeat acceptance review; not scheduled |
| Lernest | 15 Dec 2026 | Portfolio case study added 29 Dec 2026 | 28 Feb 2027: data-flow and technical evidence review |

Showcase creation dates refer to GitHub repositories, not the original start of development. I use the dates above as portfolio checkpoints, not promises that a security control or product will be ready. Earlier agreed targets remain visible below. Broad Q1 checkpoints group evidence work; they are proposed planning windows rather than newly confirmed engineering deadlines. Dates marked not scheduled remain open until I can establish a sensible target. Historical statuses retain their original evidence dates; this documentation refresh does not constitute a new technical review.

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
| P0 | Cyber Security, Networking and Forensics — NPA Cybersecurity, SCQF Level 6 | In progress | 2026–27; college timetable | Complete programme and retain assessment evidence |
| P1 | Cisco Python Essentials 1 | Completed | 10 Dec 2026 | [Credential](https://www.credly.com/badges/386b2bf0-d54e-44b8-9e30-7fd7a1d94005/public_url) |
| P1 | Networking Essentials | Completed college assessment | Dec 2026 (assessment) | Document a reproducible network diagnostic exercise |
| P1 | Linux Fundamentals | Completed college assessment | Dec 2026 (assessment) | Document a Linux hardening exercise |
| P1 | Computer Systems Architecture, Maths for Software Development and Data Security | In progress / coursework | 2026–27; college timetable | Retain assessment evidence; do not claim completion until confirmed |
| P1 | Additional networking and Linux credentials | In progress / evidence pending | No confirmed award date | Add credential links only once issued and checked |
| P0 | Cybersecurity CV and portfolio | CV prepared and portfolio published | 24 Dec 2026 (CV); 29 Dec 2026 (portfolio review) | Keep applications and public evidence current; do not publish private CV information |
| P1 | PowerShell scripting and automation | Planned | Start Jan; target 15 Mar 2027 | Build a small read-only system and security inventory script |
| P1 | Practical cybersecurity labs | Planned | Start Jan–Feb; target 31 Mar 2027 | Publish safe, reproducible exercises with findings and remediation |
| P1 | Responsible vulnerability disclosure and authorised practice | Planned | Target 31 Mar 2027 | Complete practice labs, review programme scope and prepare a reproducible sample report; no unauthorised testing |
| P2 | Advanced Entry education pathway | Planned | Jan–Mar 2027 | Verify eligibility and progression options with institutions |

**Scheduling note:** future dates are indicative personal targets, not guaranteed completion dates or confirmed institutional deadlines. Where only the month of a college assessment is recorded, no exact day is claimed. Early evidence milestones below are intended as checkpoints ahead of the existing project target dates. OPS Hub architecture documentation is targeted for 15 February 2027, and the Learnest technical case study for 28 February 2027. The public Guardian case study is already available.

## 2. Guardian — AI Code Protection

[Case study](projects/code_guardian.md) · [Workflow diagram](projects/code_guardian.md#security-workflow) · [Experimental benchmark series](projects/guardian-benchmarks.md) · [Public showcase](https://github.com/Lukson1908/guardian-showcase)

| Priority | Workstream | Status | Date / checkpoint | Next evidence / outcome |
| --- | --- | --- | --- | --- |
| P0 | Guardian 2.3.0: wider defect detection and faster checks | Released 23 Dec 2026 with a documented exception | 23 Dec 2026 release; next review Q1 2027 | Complete the open post-release correction; meet the two missed criteria in a later version |
| P0 | Security-rule coverage and regression prevention | In progress | Q1 2027 evidence target | Extend coverage and confirm it on a new unseen test set |
| P0 | CI/CD integrity and human approval governance | In progress / validation | Q1 2027 demonstration target | Demonstrate that unapproved or unverified changes cannot be accepted in a controlled test |
| P0 | N+1 and resource-efficiency protection | In progress / validation; extension returned NO-GO at independent review on 24 Dec 2026 | 24 Dec 2026 review; next acceptance not scheduled | Correct the review findings, repeat the review and confirm no loss of existing detection |
| P1 | Experimental benchmark series | Experiment 01 — CONDITIONAL GO (18 Dec); 2.3.0 release test — FAIL on two criteria (23 Dec) | Feb–Mar 2027 benchmark target | Run the next version against a fresh corpus with unchanged acceptance criteria |
| P1 | Senior-engineering quality standards | In progress / validation | Q1 2027 evidence checkpoint | Demonstrate rule coverage and evidence-based semantic review; do not imply senior professional experience |
| P1 | Evidence-driven engineering and structured agent planning | In progress / validation | Q1 2027 evidence checkpoint | Validate planning contracts, risk checks, handoffs and acceptance criteria |
| P2 | Usable owner approval workflow | Planned | Not scheduled | Evaluate a secure approval demonstration without exposing credentials or internal controls |
| P2 | Standalone product feasibility | Planned / deferred | Deferred | Consider only after core controls are validated |

**Current overall status (24 Dec 2026):** Guardian 2.3.0 is released and in use in the OPS Hub development workflow. In its release test it identified 24 of 60 unseen defects, compared with 8 for the previous version, but missed 36 and did not meet two acceptance criteria. I approved it under an exception limited to this version. Next target: publish a reproducible synthetic demonstration in Q1 2027, subject to evidence. Private test reports and security details remain private.

## 3. OPS Hub — Secure Business Automation

[Case study](projects/ops-hub.md) · [Delivery workflow diagram](projects/ops-hub.md#delivery-workflow) · [Public showcase](https://github.com/Lukson1908/ops-hub-showcase)

| Priority | Workstream | Status | Date / checkpoint | Next evidence / outcome |
| --- | --- | --- | --- | --- |
| P0 | Dependency and supply-chain remediation | Merged milestones; latest 22 Dec 2026 | 22 Dec 2026 milestone; Q1 2027 case study target | Prepare a sanitised dependency-audit case study; verify current evidence separately |
| P0 | Third-party API data integrity | Merged milestone; follow-on safeguards in validation | Q1 2027 evidence target | Demonstrate safe partial updates, explicit confirmation and regression prevention using synthetic data |
| P1 | AI agent governance and read-only analysis | In progress / validation | 15 Feb 2027 architecture checkpoint | Document least-privilege principles, human oversight and evidence-based change review |
| P1 | Requirements traceability | Audit completed 24 Dec 2026; follow-up open | 24 Dec 2026 audit; next closure not scheduled | Close the recorded gaps and describe the method in a sanitised example |
| P1 | Authorisation, resource efficiency and observability | In progress; selected dashboard improvements verified in production on 8 Dec 2026 | 8 Dec 2026 milestone; Q1 2027 evidence target | Publish a synthetic benchmark and describe its limitations |
| P1 | Server-side performance and policy-integrity regression protection | Scoped production measurement recorded 26 Dec 2026; follow-up test and evidence change merged; wider validation open | Jan–Feb 2027 follow-up target | Collect larger comparable samples, evaluate p95 and post-inactivity behaviour, verify outstanding functional checks and decision equivalence where appropriate, and complete final evidence review |
| P1 | Data provenance and policy compliance | In progress / validation | 15 Feb 2027 architecture checkpoint | Show how provenance, consent and publication eligibility are kept distinct |
| P1 | Risk assessment and engineering audit | In progress / validation | Q1 2027 evidence checkpoint | Produce a high-level risk register and evidence-to-decision example |
| P1 | Resilience, backup and recovery | Planned / open workstream | Restore exercise not scheduled | Demonstrate recovery objectives and a safe restore exercise |
| P2 | Operational automation reliability | In progress; controlled content updates verified in production on 24 Dec 2026 | 24 Dec 2026 milestone; follow-up not scheduled | Document bounded retries, safe failure handling and quality checks |
| P2 | Owner notification of AI actions and expenses | Planned | Not scheduled | Define notification content and demonstrate it with synthetic data |
| P2 | Secure interface and user workflows | In progress / validation | 15 Feb 2027 architecture checkpoint | Describe design controls and distinguish prototypes from deployed functionality |

Individual merged changes do not establish that the whole platform or security framework is production-verified.

## 4. Learnest — AI Learning Application

[Case study](projects/learnest.md) · [Public showcase](https://github.com/Lukson1908/Learnest)

| Priority | Workstream | Status | Date / checkpoint | Next evidence / outcome |
| --- | --- | --- | --- | --- |
| P2 | Secure AI learning application | In progress | 28 Feb 2027 target | Maintain the public overview and distinguish design from implementation; checkpoint 28 Feb 2027 |
| P2 | Privacy and education integrations | Planned portfolio evidence | 28 Feb 2027 target | Document a high-level data-flow diagram and privacy considerations; target 28 Feb 2027 |

## 5. Portfolio evidence and review

I will use the following checkpoints to make my progress easy to follow. The engineering workstreams in sections 2–4 and 7 are open until their stated evidence is available; I will not mark them complete merely because a calendar date has passed.

- [x] Publish a sanitised summary of historical engineering test results and confirmed production deployment records: [Verified Engineering Evidence](README.md#verified-engineering-evidence).

- [ ] Publish a small synthetic Cyber Essentials assessment covering the five technical control areas.
- [ ] Publish a networking or Linux lab with personally reproducible commands and results.
- [x] Publish the sanitised results of [Guardian Experiment 01](projects/guardian-benchmarks.md#experiment-01--comparative-code-review-benchmark); CONDITIONAL GO, further validation required.
- [x] Publish the sanitised results of the [Guardian 2.3.0 release test](projects/guardian-benchmarks.md#23-december-2026--guardian-230-release-test), including its failed criteria.
- [x] Publish high-level workflow diagrams for [Guardian](projects/code_guardian.md#security-workflow) and [OPS Hub](projects/ops-hub.md#delivery-workflow).
- [x] Publish the [Guardian executor-reported validation snapshot](projects/code_guardian.md#reported-validation-snapshot--31-december-2026) and [Sequential Thinking 2 pilot snapshot](projects/sequential-thinking-2.md#reported-pilot-snapshot--31-december-2026) (31 December 2026); independent verification and formal acceptance remain open.
- [ ] Publish a follow-up Guardian control demonstration or benchmark using a new synthetic corpus and documented negative tests.
- [x] Publish the sanitised [OPS Hub production performance and policy-integrity case study](projects/ops-hub.md#production-performance-and-policy-integrity-case-study), including role attribution, sample sizes, measurement limitations and follow-up criteria.
- [x] Publish the [Sequential Thinking 2 portfolio case study](projects/sequential-thinking-2.md) (30 December 2026), with its documented NO-GO and role attribution.
- [ ] Validate Sequential Thinking 2 against its acceptance criteria and publish sanitised evidence after the next review.
- [x] Add the [Lernest portfolio overview](projects/learnest.md) (29 December 2026); technical evidence remains planned.
- [ ] Publish an OPS Hub API-integrity case study using synthetic data.
- [ ] Publish a dependency-remediation case study with a sanitised before/after example.
- [ ] Add PowerShell security automation evidence after completing the exercise.
- [ ] Link verified evidence from the public case studies and professional profile.

Before changing a status, verify the latest authoritative record. Separate local tests, independent review, merge and production verification. Do not publish private issue links, source code, vulnerabilities, credentials, customer data, internal logs or operational configurations. Never present AI-generated implementation as personally authored code or planned learning as a completed qualification.

### Proposed evidence delivery schedule — Q1 2027

| Target | Deliverable | Completion criterion |
| --- | --- | --- |
| 15 January | Guardian case study review | Review the published case study and specify a synthetic demonstration and independent validation plan |
| January | Cyber Essentials sample assessment | Five technical control areas, evidence checklist and an example remediation plan, clearly labelled as a learning exercise |
| January | Networking or Linux lab | Reproducible commands, expected and observed results, and a concise write-up |
| January–February | PowerShell automation | Read-only inventory script demonstrated on an authorised lab environment |
| January–February | OPS Hub performance and policy-integrity follow-up | Collect a larger representative sample; distinguish warm and post-inactivity measurements, report p95 only when supported, verify outstanding functional and policy-integrity evidence, and record a scoped acceptance decision |
| 15 February | OPS Hub architecture case study | Sanitised system boundaries, high-level trust decisions and evidence of a defined scope |
| 28 February | Lernest data-flow and privacy evidence | High-level data-flow diagram, data categories, open design decisions and validation plan; no production claim |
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
| 29 December 2026 | Portfolio | Reviewed public repository documentation and project dates; added Lernest case study and clarified evidence checkpoints. | Portfolio documentation only; no new engineering acceptance or qualification claimed. |
| 29 December 2026 | Sequential Thinking 2 | A separate AI-assisted reviewer tested the 2.0 candidate and evaluated its acceptance criteria. | 99/99 targeted and 3,772/3,772 regression tests passed in the recorded local runs, but the formal result remained FAIL / NO-GO. No deployment or activation is claimed. |
| 30 December 2026 | Portfolio | Added Sequential Thinking 2 and clarified my ownership, supervision and AI's code and test execution role across all projects. | Documentation milestone only. |
| 31 December 2026 | Guardian | Published an executor-reported mutation and validation snapshot. | 1,608/1,608 tested mutations detected; independent archive verification pending. [Scope](projects/code_guardian.md#reported-validation-snapshot--31-december-2026). |
| 31 December 2026 | Sequential Thinking 2 | Published an eight-pair efficiency pilot snapshot. | 60 → 43 logical reads; 17 → 0 repeated reads; 662 B → 504 B text trace size. Reported pilot, not production evidence or formal acceptance. [Scope](projects/sequential-thinking-2.md#reported-pilot-snapshot--31-december-2026). |

**Reporting standard:** record the date of each confirmed milestone, the project, a general activity description and its evidence-based status. Where known, distinguish detection, response, correction, local verification, integration and production verification. Do not invent dates or imply an incident, breach or successful remediation where evidence does not establish one. Keep all sensitive findings, technical details and internal references in private records. I originate, direct and supervise my projects and make all project decisions. AI agents write code and execute tests and associated technical verification; I retain final acceptance authority.

The private engineering tracker remains the source of detailed OPS Hub and Guardian execution tasks. This roadmap is the single public career-level summary and should be updated rather than duplicated.

## 7. Sequential Thinking 2 — Custom MCP Integration

[Case study](projects/sequential-thinking-2.md)

I initiated this extension of the existing Sequential Thinking MCP tool, defined its objectives, architecture, security requirements and acceptance criteria, and supervise all work. AI agents write the code and run tests under my direction; I make the project and release decisions.

| Priority | Workstream | Status | Date / checkpoint | Next evidence / outcome |
| --- | --- | --- | --- | --- |
| P0 | Custom MCP integration and structured client-side planning | In development / validation | Extension commissioned 11 Dec 2026; no release date confirmed | Validate the planning contract, bounded execution and compatibility with intended clients |
| P0 | Evidence integrity, requirements traceability and approval controls | FAIL / NO-GO for the reviewed 2.0 candidate | 29 Dec 2026 review; next acceptance not scheduled | Correct remaining findings, expand negative tests and repeat separate AI-assisted review |
| P1 | Regression and resource-efficiency evaluation | Local evidence recorded; broader validation open | 29 Dec 2026 review | Evaluate comparable synthetic tasks, report test scope and measurement limitations |
| P0 | Integration, release and production verification | Not approved for the reviewed candidate | Not scheduled | Verify required controls, obtain my explicit approval and confirm authorised runtime behaviour before calling the extension released |

The existing MCP tool and the 2.0 extension are distinct. An earlier integration milestone merged on 19 December 2026; that does not establish production activation of the 2.0 candidate. The 29 December review remains a FAIL / NO-GO despite reported passing local test suites. No production readiness or generalised efficiency improvement is claimed. The 31 December published pilot records scoped before/after measurements; independent verification and formal acceptance remain open. No new engineering deadline is implied by this portfolio update.
