# Lukasz Aleksandrowicz | Cybersecurity Portfolio

*Last updated: 24 December 2026*

## About Me

I am a cybersecurity student at Edinburgh College with a strong interest in application security, secure software development, automation and artificial intelligence.

Alongside my studies, I develop practical technology projects, focusing on security, data protection, software reliability and the responsible use of AI.

My goal is to secure my first professional cybersecurity role in the UK, ideally as a trainee Cyber Essentials Assessor under mentorship, or in junior cybersecurity, application security, DevSecOps or security automation. I am interested in opportunities in Edinburgh, across Scotland and remotely within the UK.

## Projects

### Guardian — AI Code Protection

An ongoing project focused on protecting software development environments against security vulnerabilities, coding errors and regressions introduced by AI coding agents.

**Current release: Guardian 2.3.0**, in use in the OPS Hub development workflow since 23 December 2026. It was released under a documented owner exception, because two of its acceptance criteria were not met.

[Explore Guardian — Project Case Study](projects/code_guardian.md) · [Workflow diagram](projects/code_guardian.md#security-workflow) · [Experimental benchmark series](projects/guardian-benchmarks.md) · [Guardian public showcase](https://github.com/Lukson1908/guardian-showcase)

Key areas:

- Automated security and code quality checks
- Vulnerability detection
- Regression prevention
- Secure CI/CD pipelines
- Code integrity and approval mechanisms
- Performance and resource efficiency
- AI-generated code validation

### OPS Hub — Business Automation Platform

An e-commerce management and automation platform integrating AI agents, external services and business operations.

[Explore the OPS Hub case study](projects/ops-hub.md) · [Delivery workflow diagram](projects/ops-hub.md#delivery-workflow) · [Public showcase](https://github.com/Lukson1908/ops-hub-showcase)

Key areas:

- Application and API security
- Database security
- Access control
- Automated testing
- Error monitoring
- Secure system integrations
- AI agent management

### Lernest — AI Learning Application

An ongoing iOS educational application project combining artificial intelligence, personalised learning materials and educational integrations, including Moodle.

[Explore the Lernest public showcase](https://github.com/Lukson1908/Learnest)

## Verified Engineering Evidence

**Evidence reviewed: 24 December 2026.** Selected, sanitised outcomes cross-checked against private GitHub engineering records and Vercel deployment metadata.

| Date (UTC) | Project | Documented evidence | Verification scope |
| --- | --- | --- | --- |
| 12 December 2026 | Guardian | 678/678 targeted automated tests passed; 68/68 selected mutation tests detected the introduced faults. | Historical local test report; full validation not established. |
| 13–14 December 2026 | OPS Hub | 5,383 automated tests passed, 5 skipped; corrective change merged. | Historical local regression report and GitHub merge record. |
| 17 December 2026 | OPS Hub | Security findings addressed; corrective update checked and merged. | Local audit and GitHub merge record; no general security guarantee. |
| 17 December 2026 | Guardian | 797/797 targeted automated tests passed; separate AI-assisted review recorded a passing result for a defined subset. | Local test report and scoped review; overall acceptance pending. |
| 18 December 2026 | Guardian | A further engineering assurance milestone merged into the source repository. | GitHub merge confirmed; full enforcement and final acceptance not established. |
| 22 December 2026 | OPS Hub | A high-severity dependency advisory was remediated; the production dependency audit then reported no known vulnerabilities. | Project audit record and GitHub merge record; valid at the time of the check only. |
| 23 December 2026 | Guardian | Version 2.3.0 released: 9,050 automated tests passed, 62 skipped, none failed. | CI record, AI-assisted independent review, owner approval and merge; released under a documented exception. |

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

**Evidence transparency:** The underlying reports and deployment records are retained privately. These public summaries were cross-checked against those records but are not independently reproducible public test artefacts or third-party certifications. AI-assisted reviews are separate from the implementation work where documented; they are not external professional audits. My role is original concept and architecture, defining requirements, directing development, reviewing evidence and controlling approvals; code implementation and technical verification are AI-assisted.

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
- Git and GitHub
- Secure software development
- Automated testing
- Vulnerability detection
- CI/CD security
- AI-assisted development

## Education

**Edinburgh College**

NPA Cybersecurity — SCQF Level 6 (in progress; 2026–27 academic year)

## Certifications and Achievements

- **Python Essentials 1 — Cisco Networking Academy** | Completed 10 December 2026 | [Verify Credential on Credly](https://www.credly.com/badges/386b2bf0-d54e-44b8-9e30-7fd7a1d94005/public_url)
- **Networking Essentials — Edinburgh College** | College assessment passed (December 2026).
- **Linux Fundamentals — Edinburgh College** | College assessment successfully passed.

## Career and Project Roadmap

[View the cybersecurity career and project roadmap](ROADMAP.md) — current milestones, status definitions and planned portfolio evidence across education, Guardian, OPS Hub and Learnest.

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

This repository documents my practical experience, technical achievements and continuous professional development in cybersecurity.

## Contact

Connect with me on [LinkedIn](https://www.linkedin.com/in/lukas-aleksandrowicz-a44388164).

Open to entry-level cybersecurity opportunities, mentorship and professional networking.
Project documentation and selected examples will be published without exposing confidential information, proprietary source code or sensitive system configurations.

---

*Continuously learning, building and improving.*
