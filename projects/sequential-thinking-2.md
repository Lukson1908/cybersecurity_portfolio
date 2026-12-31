# Sequential Thinking 2 — Custom MCP Integration & AI Workflow Governance

*Public case study added: 30 December 2026 | Latest engineering acceptance record reviewed: 29 December 2026*

**Status:** In development / validation — latest reviewed 2.0 candidate: FAIL / NO-GO.

## Why I started this project

I initiated Sequential Thinking 2 within OPS Hub because I wanted a more structured, accountable way to direct AI agents while planning complex engineering work, evaluating risks, tracking requirements and reviewing evidence before changes are accepted.

My project extends an existing Model Context Protocol (MCP) Sequential Thinking implementation. The original upstream engine is provided by the [Model Context Protocol project](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking); I do not claim to have invented the upstream engine, MCP or the general sequential-thinking method. My contribution is the concept, architecture, requirements, governance model and direction of my custom integration and 2.0 extension.

## My role — Project Creator, System Designer & Owner

I originated the extension's concept and set its objectives, architecture, requirements, security standards and acceptance criteria. I supervise the entire development process, assign work, review results and make all project decisions.

I use AI agents to write code and execute tests, including associated technical verification and reporting, under my direction. I retain final authority over changes, acceptance and deployment. I do not claim to have personally written the AI-generated code or personally executed the tests performed by AI.

## Design and security objectives

- Secure MCP server / connector integration with authenticated access and isolation between requests.
- Structured client-side planning with traceable requirements, evidence, risks and acceptance criteria.
- Explicit distinction between verified facts, assumptions and missing or outdated evidence.
- Bounded workflows, controlled resource use and safe termination when evidence or approval is missing.
- Human-controlled acceptance and release, with no autonomous expansion of permissions.
- Regression prevention and compatibility with intended AI clients.

These are the extension's design and validation objectives, not a claim that all controls are implemented, active or verified in production.

## Technical scope

The existing adapter uses an upstream MCP engine adapted for stateless HTTP operation. The 2.0 work adds a custom client-side planning and validation approach rather than replacing the MCP standard. Security-related areas include authentication, input validation, request isolation, evidence integrity, acceptance checks and test design.

The intended integration and governance workflow is:

```mermaid
flowchart TD
    A[My requirements and approval criteria] --> B[Structured planning and risk checks]
    B --> C[AI code implementation]
    C --> D[AI-executed tests and evidence review]
    D --> E{My acceptance decision}
    E -->|Not accepted| C
    E -->|Approved| F[Authorised release and runtime verification]
```

This is a high-level intended workflow, not a diagram of verified production enforcement.

## Evidence and current status

| Date (UTC) | Milestone | Recorded status |
| --- | --- | --- |
| 11 December 2026 | I commissioned the 2.0 extension for structured engineering analysis and audit workflows. | Requirements and development direction established. |
| 19 December 2026 | An earlier integration milestone was merged. | Merge confirmed; production activation of the 2.0 extension was not established. |
| 29 December 2026 | A separate AI-assisted acceptance review evaluated a corrected 2.0 candidate. | 99/99 targeted local tests and 3,772/3,772 related regression tests passed in recorded runs; formal acceptance remained FAIL / NO-GO. |

The acceptance reviewer found remaining evidence-integrity and regression gaps not covered by the passing test suites. I retain the distinction between successful test execution and successful acceptance. The latest reviewed candidate is not approved for integration, deployment or activation. The test counts refer to specific historical local runs and do not establish complete coverage or production readiness.

## Reported pilot snapshot — 31 December 2026

![Sequential Thinking 2.0 pilot comparison](../assets/sequential-thinking-2-pilot.webp)

The project-owner-supplied pilot summary, shared publicly on 31 December 2026, compares eight measurement pairs before and after introducing the structured workflow:

| Metric | Before | After | Reported change |
| --- | ---: | ---: | ---: |
| Logical reads | 60 | 43 | −28.33% |
| Repeated reads | 17 | 0 | −100% |
| Text trace size | 662 B | 504 B | −23.87% |

The validation snapshot reports **118/118 Vitest** and **23/23 Node** tests passing. These are pilot results from the supplied summary, not production measurements or independent acceptance evidence. The small sample does not establish a general efficiency gain, model-quality improvement, or cost saving. The raw measurements have not been independently verified for this publication. The 29 December NO-GO remains the latest documented formal acceptance outcome; this pilot does not override it.

## Next steps and limitations

- Correct the outstanding integrity and regression findings and add targeted negative tests.
- Repeat acceptance review in a separate AI session from implementation, on the corrected version.
- Verify intended client compatibility, authorised release and production behaviour before claiming completion.
- Publish a sanitised, reproducible synthetic demonstration with clearly stated test and measurement limitations.

No new release deadline, production effectiveness figure or security certification is claimed. The acceptance record is an internal AI-assisted technical review, not an external professional audit. Private source code, internal tracker links, detailed findings, credentials and operational configurations are not published.

[Portfolio](../README.md) · [Roadmap](../ROADMAP.md#7-sequential-thinking-2--custom-mcp-integration) · [OPS Hub case study](ops-hub.md) · [Guardian case study](code_guardian.md)
