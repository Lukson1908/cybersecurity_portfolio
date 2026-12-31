# Guardian — AI Code Protection & Security Framework

## Project Overview

I created Guardian as an independent cybersecurity and software quality project because I wanted to improve the safety, reliability and integrity of AI-assisted software development.

My aim is to address risks associated with AI-generated code through automated checks, engineering standards and structured verification. I do not treat a passing check as proof that software is secure.

**Public showcase created:** 15 December 2026 · **Latest documented release:** 23 December 2026 · **Next portfolio checkpoint:** 15 January 2027 (case study review; not a release deadline).

[Public showcase](https://github.com/Lukson1908/guardian-showcase) · [Roadmap](../ROADMAP.md#2-guardian--ai-code-protection)

## Key Security Areas

- Application security and secure software development
- AI-generated code validation
- Static code analysis
- Vulnerability and dependency scanning
- Regression prevention
- Software supply chain security
- CI/CD security and quality gates
- Code integrity and approval controls
- N+1 detection and resource efficiency
- Automated testing and security monitoring

## Security Workflow

```mermaid
flowchart TD
    A[Approved requirement] --> B[Risk assessment and plan]
    B --> C[AI-assisted implementation]
    C --> D{Guardian checks on changed code}
    D -->|Block: evidence of a defect| C
    D -->|Review required: cannot be proven safe| E[Independent semantic review]
    D -->|Pass| F[CI: tests, static analysis, dependency audit]
    E -->|Fail| C
    E -->|Pass| F
    F -->|Fail| C
    F -->|Pass| G{Owner approval}
    G -->|Rejected| C
    G -->|Approved| H[Merge and deployment]
    H --> I[Production verification and evidence record]
    I -.->|Lessons and new regression tests| B
```

The diagram shows the intended process at a high level. It does not describe the complete internal implementation, and full technical enforcement of every step is not yet established.

| Outcome | Meaning |
| --- | --- |
| Block | The check found evidence of a defect. The change must be corrected. |
| Review required | The tool cannot prove the change safe or unsafe. A reviewer other than the author must assess it. |
| Pass | No rule was triggered. This is not proof that the code is correct; tests and approval still apply. |

## Technologies and Tools

- GitHub and GitHub Actions
- TypeScript and Node.js
- SonarCloud
- Semgrep
- Sentry
- Vitest
- Playwright
- Graphify

## My Role — Founder, System Designer & Project Owner

I developed the original concept, requirements and security approach for Guardian.

I am responsible for the project's overall strategy, system design, security requirements, protection mechanisms, engineering standards and development direction.

I originate the project ideas, define the architecture, requirements and acceptance criteria, supervise the entire development process and make all project decisions. I use AI agents to write the code and execute tests, including the associated technical verification and reporting. I review their results and retain final authority over changes, acceptance and deployment.

My responsibilities include:

- Developing original security and code protection concepts.
- Designing system architecture and protection mechanisms.
- Defining security and engineering standards.
- Identifying risks and developing preventive strategies.
- Directing and supervising AI-executed code implementation and testing.
- Reviewing technical evidence and validation results.
- Overseeing quality assurance and production readiness.

Guardian represents my ability to transform original ideas into practical technical solutions by combining cybersecurity principles, systems thinking and AI-assisted software development.

## Project Objectives

- Reduce security risks associated with AI-generated code.
- Prevent unsafe or unverified changes from reaching production.
- Improve software reliability and maintainability.
- Establish repeatable security validation processes.
- Balance security, performance and operational efficiency.

## Experimental Benchmarks

- [Experiment 01 — Comparative code-review benchmark (18 December 2026)](guardian-benchmarks.md#experiment-01--comparative-code-review-benchmark): CONDITIONAL GO.
- [Guardian 2.3.0 release test (23 December 2026)](guardian-benchmarks.md#23-december-2026--guardian-230-release-test): FAIL against two of its criteria; released under a documented owner exception.

These are controlled synthetic tests with stated limitations. Individual experiments are not general effectiveness ratings.

## Reported validation snapshot — 31 December 2026

![Guardian executor-reported mutation testing and validation metrics](../assets/guardian-executor-report.webp)

An executor report shared on 31 December 2026 records the following scoped results:

| Reported check | Result |
| --- | ---: |
| Mutations detected | 1,608/1,608 |
| Shards completed | 48/48 |
| Non-mutated tests passed | 1,592/1,592 |
| Smaller test suites passed | 4,336/4,336 |

**Verification status:** executor-reported; independent archive verification pending. The revision shown in the supplied graphic exists in the private engineering repository, but the raw outputs, scope, scoring and completeness have not been independently verified for publication. These counts are separate reported measures and may overlap; they must not be summed as unique tests. Detection of the tested mutation catalogue is not evidence of universal bug detection, a new release, or production readiness. This snapshot does not supersede the earlier release benchmark or its failed acceptance criteria.

## Project Status

**Updated: 24 December 2026.** Active development and use within a private software environment.

- **Released:** Guardian 2.3.0 was merged and deployed on 23 December 2026, after automated tests, an AI-assisted independent review and my approval. The project record confirms that the new version assessed real pull requests after release.
- **Improved in 2.3.0:** wider detection of concurrency errors and lost exceptions, and a shorter command-line check (median 32.5 s reduced to 2.6 s for eight changed files in an internal measurement).
- **In validation:** extended protection against repeated database and API calls (N+1). An independent review on 24 December 2026 returned NO-GO, so it is not merged.
- **Still open:** a post-release correction, full technical enforcement of owner review, and a new benchmark on unseen data.

## What I learned and what comes next

The release benchmark showed me why a larger number of automated tests does not automatically mean that a tool is ready or effective on unfamiliar code. I approved 2.3.0 under a documented exception because it improved on the version already in use, while keeping the two failed criteria visible.

My next objective is to define a reproducible synthetic demonstration, evaluate previously unseen examples and compare the results against the existing criteria. I also want to demonstrate owner approval and negative tests without exposing the private implementation. These are planned evidence activities for Q1 2027, not completed controls.

## Confidentiality

This case study provides a high-level overview of the project. Proprietary source code, internal security configurations and confidential operational information are not publicly disclosed.
