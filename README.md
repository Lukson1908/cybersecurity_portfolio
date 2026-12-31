# Lukasz Aleksandrowicz | Cybersecurity Portfolio

*Last updated: 31 December 2026 | Edinburgh, Scotland, UK*

## About Me

I am a cybersecurity student at Edinburgh College with a strong interest in application security, secure software development, automation and artificial intelligence.

Alongside my studies, I originate, design and direct practical technology projects, focusing on security, data protection, software reliability and the responsible use of AI.

My goal is to secure my first professional cybersecurity role in the UK, ideally as a trainee Cyber Essentials Assessor under mentorship, or in junior cybersecurity, application security, DevSecOps or security automation. I am interested in opportunities in Edinburgh, across Scotland and remotely within the UK.

## My role across all projects — human-led, AI-assisted development

I am the originator, system designer and project owner of my own projects. I define their concepts, objectives, architecture, requirements, security standards and acceptance criteria, supervise the development process and make all project decisions. I use AI agents as technical execution tools to write code and run tests, including the associated technical verification and reporting. I review the results and retain final authority over changes, acceptance and deployment. I do not claim to have personally written AI-generated code or to have performed tests executed by AI.

This distinction applies to Guardian, OPS Hub, Lernest and my custom Sequential Thinking 2 extension. Existing upstream libraries and standards are acknowledged; I do not claim to have invented them.

## Portfolio at a glance

| Project / area | Current position | Evidence / next step |
| --- | --- | --- |
| Guardian | 2.3.0 released with a documented exception, 23 Dec 2026 | [Case study](projects/code_guardian.md) · [Benchmark limitations](projects/guardian-benchmarks.md) |
| OPS Hub | Operational platform; selected production evidence recorded 26 Dec 2026 | [Case study](projects/ops-hub.md) |
| Sequential Thinking 2 | Custom MCP integration and governance extension; latest separate AI-assisted review, 29 Dec 2026: NO-GO for the 2.0 candidate | [Case study](projects/sequential-thinking-2.md) · [Roadmap](ROADMAP.md#7-sequential-thinking-2--custom-mcp-integration) |
| Lernest | Ongoing development; public showcase created 15 Dec 2026 | [Case study](projects/learnest.md) |
| Career development | Studying at Edinburgh College; seeking my first supervised cybersecurity role | [Education and roadmap](ROADMAP.md#1-career-and-education) |

## Projects

### Guardian — AI Code Protection

I started Guardian because I wanted a safer way to develop software with AI coding agents. I focus on detecting security issues, coding errors and regressions before changes reach production.

**Current release: Guardian 2.3.0**, in use in the OPS Hub development workflow since 23 December 2026. It was released under a documented owner exception, because two of its acceptance criteria were not met.

[Explore Guardian — Project Case Study](projects/code_guardian.md) · [Workflow diagram](projects/code_guardian.md#security-workflow) · [Experimental benchmark series](projects/guardian-benchmarks.md) · [Guardian public showcase](https://github.com/Lukson1908/guardian-showcase)

![Guardian executor-reported mutation testing and validation metrics](assets/guardian-executor-report.webp)

*Reported validation snapshot (shared 31 December 2026): 1,608/1,608 tested mutations detected; 48/48 shards completed; 1,592/1,592 non-mutated tests and 4,336/4,336 smaller-suite tests passed. Independent archive verification remains pending. This is not a universal detection or production-readiness claim. [Scope and limitations](projects/code_guardian.md#reported-validation-snapshot--31-december-2026).*

Key areas:

- Automated security and code quality checks
- Vulnerability detection
- Regression prevention
- Secure CI/CD pipelines
- Code integrity and approval mechanisms
- Performance and resource efficiency
- AI-generated code validation

### OPS Hub — Business Automation Platform

I designed OPS Hub to manage and automate my e-commerce business while integrating external services and AI agents. My focus is safe data handling, reliable automation and accountable development.

[Explore the OPS Hub case study](projects/ops-hub.md) · [Delivery workflow diagram](projects/ops-hub.md#delivery-workflow) · [Public showcase](https://github.com/Lukson1908/ops-hub-showcase)

Key areas:

- Application and API security
- Database security
- Access control
- Automated testing
- Error monitoring
- Secure system integrations
- AI agent management

### Sequential Thinking 2 — Custom MCP Integration & AI Workflow Governance

I initiated and directed my own extension of the existing Sequential Thinking MCP tool within OPS Hub. I set the requirements for structured planning, evidence traceability, risk controls, bounded resource use and human approval. AI agents implement the code and execute tests under my supervision; the agents have no decision or release authority.

**Status:** In development / validation. The latest recorded review on 29 December 2026 returned FAIL / NO-GO for the 2.0 candidate despite passing targeted and regression tests. This is not a released or production-verified upgrade.

[Explore the Sequential Thinking 2 case study](projects/sequential-thinking-2.md) · [Roadmap](ROADMAP.md#7-sequential-thinking-2--custom-mcp-integration)

![Sequential Thinking 2.0 pilot comparison: logical reads, repeated reads and text trace size](assets/sequential-thinking-2-pilot.webp)

*Pilot snapshot (shared 31 December 2026): logical reads 60 → 43; repeated reads 17 → 0; text trace size 662 B → 504 B across eight measurement pairs. The supplied report also records 118/118 Vitest and 23/23 Node tests passing. These are pilot results, not production evidence or a reversal of the formal NO-GO. [Method and limitations](projects/sequential-thinking-2.md#reported-pilot-snapshot--31-december-2026).*

Key areas:

- Model Context Protocol (MCP) server and connector integration
- Secure API integration and authentication design
- Structured AI agent workflows and requirements traceability
- Evidence integrity, regression prevention and human-controlled acceptance

### Lernest — AI Learning Application

I designed Lernest as an iPhone learning application to explore personalised study support, AI tutoring and educational integrations, including Moodle. These are development objectives; I am not claiming a released application.

[Read my Lernest case study](projects/learnest.md) · [Public showcase](https://github.com/Lukson1908/Learnest)

## Verified Engineering Evidence

**Evidence reviewed: 27 December 2026.** Selected, sanitised outcomes cross-checked against private GitHub engineering records and Vercel deployment metadata.

| Date (UTC) | Project | Documented evidence | Verification scope |
| --- | --- | --- | --- |
| 12 December 2026 | Guardian | 678/678 targeted automated tests passed; 68/68 selected mutation tests detected the introduced faults. | Historical local test report; full validation not established. |
| 13–14 December 2026 | OPS Hub | 5,383 automated tests passed, 5 skipped; corrective change merged. | Historical local regression report and GitHub merge record. |
| 17 December 2026 | OPS Hub | Security findings addressed; corrective update checked and merged. | Local audit and GitHub merge record; no general security guarantee. |
| 17 December 2026 | Guardian | 797/797 targeted automated tests passed; separate AI-assisted review recorded a passing result for a defined subset. | Local test report and scoped review; overall acceptance pending. |
| 18 December 2026 | Guardian | A further engineering assurance milestone merged into the source repository. | GitHub merge confirmed; full enforcement and final acceptance not established. |
| 22 December 2026 | OPS Hub | A high-severity dependency advisory was remediated; the production dependency audit then reported no known vulnerabilities. | Project audit record and GitHub merge record; valid at the time of the check only. |
| 23 December 2026 | Guardian | Version 2.3.0 released: 9,050 automated tests passed, 62 skipped, none failed. | CI record, AI-assisted independent review, owner approval and merge; released under a documented exception. |
| 26 December 2026 | OPS Hub | A targeted server-side optimisation reduced the observed median function duration from 5.789 s to 2.195 s (62.1%) and mean CPU time from 4.649 s to 1.050 s (77.4%) in one production workflow; a follow-up regression test detected 13/13 selected mutations. | Small before/after production telemetry sample (7/6 observations for the main view); AI-assisted review, targeted local tests and subsequent successful CI and merge. Not a p95, full browser-load or platform-wide security claim. |

### Guardian — Experimental benchmark evidence

**18 December 2026 · Experiment 01 (CONDITIONAL GO):** In a controlled synthetic TypeScript comparison, the existing checks identified 5 of 24 seeded defects and the combined checks with Guardian identified 15 of 24. Guardian added seven blocking-severity findings and three advisory findings. No clean controls were flagged (0/6). This is one internal experiment, not a general effectiveness or production-readiness claim. [Read the experimental methodology, results and limitations](projects/guardian-benchmarks.md).

**23 December 2026 · Guardian 2.3.0 release test (FAIL, released with an exception):** On 60 previously unseen synthetic code pairs, version 2.3.0 identified 24 defects, compared with 8 for version 2.2.0, and lost no earlier detection. It still missed 36 of 60, and did not meet two acceptance criteria: precision of new alerts and zero blocked correct examples. I approved the release because it performed better than the version already in use; the test result remains recorded as a FAIL. [Read the results and limitations](projects/guardian-benchmarks.md#23-december-2026--guardian-230-release-test).

### Production deployment evidence

Vercel records for OPS Hub confirm that the corresponding integrated revisions reached **READY** in the production environment. The dates below are deployment creation dates (UTC), not the time at which runtime verification was completed.

| Deployment date | Associated milestone | Vercel status |
| --- | --- | --- |
| 14 December 2026 | OPS Hub corrective release | Production — READY |
| 17 December 2026 | OPS Hub maintenance and remediation release | Production — READY |
| 18 December 2026 | OPS Hub release including a Guardian engineering milestone | Production — READY |
| 23 December 2026 | OPS Hub release including Guardian 2.3.0 | Production — READY |

READY confirms a successful deployment state, not successful end-to-end testing, active enforcement of every control or proof of an absence of vulnerabilities. Test counts above describe separate historical runs and must not be added together or treated as current coverage.

### Production performance and policy-integrity evidence — 26 December 2026

A targeted optimisation in OPS Hub reduced redundant processing and was designed to retain existing media-use policy decisions. In a small production sample, the main internal list's median server-side function duration fell from 5.789 s to 2.195 s (62.1%), and mean CPU time fell from 4.649 s to 1.050 s (77.4%). Six post-change observations were compared with seven baseline observations. The first opening after a period of inactivity still took approximately 6 seconds.

A separate follow-up change strengthened automated regression coverage, including 13 of 13 selected mutations detected during the scoped review and 1,107 targeted tests passed with one skipped. The follow-up added tests and evidence documentation rather than implementing the application optimisation itself.

I commissioned, directed and supervised this work as the project owner. I defined the requirements and security expectations and retained all approval decisions. AI agents wrote the code, executed tests and produced the associated technical verification and measurement reports. The underlying evidence is private and is not an external audit. These results do not demonstrate platform-wide performance or security, user-perceived page-load improvement, a reliable p95, or production equivalence of all policy decisions.

[Read the OPS Hub case study and measurement limitations](projects/ops-hub.md#production-performance-and-policy-integrity-case-study)

**Evidence transparency:** The underlying reports and deployment records are retained privately. These public summaries were cross-checked against those records but are not independently reproducible public test artefacts or third-party certifications. AI-assisted reviews are separate from the implementation work where documented; they are not external professional audits. I originate and direct my projects, set requirements and acceptance criteria, supervise AI execution and make all project decisions. AI agents write the code and run tests, including associated verification and reporting; they do not approve their own work or make project decisions.

[Public OPS Hub store](https://opshubshop.co.uk) · [Guardian showcase](https://github.com/Lukson1908/guardian-showcase) · [Security activity and progress log](ROADMAP.md#6-security-activity-and-progress-log)

## Interface Design Previews

### OPS Hub Command Center

![OPS Hub dashboard design comparison — approved direction is the lower Variant 3](assets/ops-hub-dashboard-design.jpeg)

*Design reference only: the lower Variant 3 is the selected direction. All displayed financial and operational figures are illustrative, not actual business results. The design is not a screenshot of the deployed interface; the production branding and implementation may differ.*

[Explore the OPS Hub Command Center showcase](https://github.com/Lukson1908/ops-hub-showcase)

## Technical Skills

- Cybersecurity fundamentals
- Network security
- Python programming
- Linux fundamentals
- Windows and Linux systems fundamentals
- Git, GitHub and GitHub Actions
- Secure software development
- Automated testing
- Vulnerability detection
- CI/CD security
- AI-assisted development

### Applied project-design and governance experience

- MCP server / connector integration design and supervision
- Secure API integration and authentication requirements
- AI agent workflow governance and evidence traceability
- Test strategy, acceptance criteria and AI-executed verification oversight

These describe my project design and oversight experience, not a claim of independently authored MCP server code or a professional certification.

## Education

**Edinburgh College**

Cyber Security, Networking and Forensics — NPA Cybersecurity, SCQF Level 6 (in progress; 2026–27 academic year).

My studies include Networking Essentials, Computer Systems Architecture, Maths for Software Development, Data Security and Linux. I am continuing to build hands-on evidence alongside my college assessments.

## Certifications and Achievements

- **Python Essentials 1 — Cisco Networking Academy** | Completed 10 December 2026 | [Verify Credential on Credly](https://www.credly.com/badges/386b2bf0-d54e-44b8-9e30-7fd7a1d94005/public_url)
- **Networking Essentials — Edinburgh College** | College assessment passed (December 2026).
- **Linux Fundamentals — Edinburgh College** | College assessment successfully passed (December 2026).

I distinguish college assessment passes from separately awarded Cisco or Linux badges. I do not list an additional badge as completed until I have the credential.

## Career and Project Roadmap

[View the cybersecurity career and project roadmap](ROADMAP.md) — current milestones, status definitions and planned portfolio evidence across education, Guardian, OPS Hub, Sequential Thinking 2 and Learnest.

## Current Learning Roadmap

- PowerShell scripting and automation: planned practical development in system administration, network diagnostics, security auditing and API/CLI automation.
- Cyber Essentials Assessor pathway: exploring trainee opportunities and developing relevant knowledge.
- Practical cybersecurity lab: planned hands-on exercises and documented learning outcomes.
- Responsible vulnerability disclosure: planned practice in authorised labs and programmes, with scope verification and evidence-based reporting.

[Indicative Q1 2027 milestone schedule](ROADMAP.md#proposed-evidence-delivery-schedule--q1-2027).

These are development objectives, not completed qualifications.

## Professional Interests

- Application Security
- DevSecOps
- AI Security
- Security Automation
- Threat Detection
- Secure Software Engineering

## Portfolio Purpose

I use this repository to document my practical projects, what I have learned, the evidence I can share and the areas where I still need to improve. I welcome feedback and mentorship. [Project index and review checkpoints](ROADMAP.md#project-directory-and-checkpoints).

## Contact

Connect with me on [LinkedIn](https://www.linkedin.com/in/lukas-aleksandrowicz-a44388164).

Open to entry-level cybersecurity opportunities, mentorship and professional networking.
Project documentation and selected examples will be published without exposing confidential information, proprietary source code or sensitive system configurations.

---

*Continuously learning, building and improving.*
