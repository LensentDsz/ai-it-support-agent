# AI-assisted IT Support Agent

**Endpoint troubleshooting with AI, human approval and auditable diagnostics.**

![Status: proof of concept](https://img.shields.io/badge/status-proof%20of%20concept-blue) ![Tests: 48 passed, 1 skipped](https://img.shields.io/badge/tests-48%20passed%20%7C%201%20skipped-green) ![Data: synthetic examples](https://img.shields.io/badge/demo-synthetic%20data-lightgrey)

[View the mobile-friendly project overview](AI-IT-Support-Mobile-Preview.png)

## Why I built it

IT support often involves repeatedly gathering system information, checking policies and interpreting symptoms before a repair can be proposed. I wanted to explore how AI could make this workflow more efficient without giving a model unrestricted access to an endpoint.

This project is my proof of concept for an AI-assisted support workflow. I defined the diagnostic scope and human approval requirements, used AI to accelerate development and iteration, and validated the behavior with automated tests and synthetic cases.

## How it works

```mermaid
flowchart TD
  A[IT operator describes a problem] --> B[AI coordinator]
  B --> C[Diagnostic agent]
  B --> D[Security review]
  B --> E[QA review]
  C --> F[Local diagnostic gateway]
  A --> G[Scoped human authorization]
  G --> F
  F --> H[Approved read-only diagnostics]
  H --> I[Validated, minimized metrics]
  I --> B
  F --> J[Local audit record]
  B --> K[Evidence, likely causes and next steps]
  K -. Repair requires separate approval .-> A
```

The AI coordinates troubleshooting. A local gateway controls what it can request. The human operator remains responsible for authorization and any system changes.

## Technology

| Component | Role |
|---|---|
| Python | Local diagnostic logic, MCP interface, data validation and operator CLI |
| OpenCode | Multi-agent orchestration and natural-language interface |
| PowerShell / Shell | Fixed Windows and macOS diagnostic scripts |
| SSH | Authorized remote diagnostic transport |
| SQLite | Local audit and job state |
| Ollama / approved model APIs | Optional model inference |

## What I implemented

- **Structured AI workflow:** coordinator, diagnostic specialist, security review and quality assurance.
- **Fixed diagnostic operations:** network, display, power, policy, system, Windows updates, printer and related endpoint indicators.
- **Human-in-the-loop access:** verified endpoint identity, limited read-only sessions, distinct approval for repairs.
- **Minimized model inputs:** validated numerical and Boolean indicators rather than raw records.
- **Auditability:** local task state and authorization/release records.
- **Reduced approval friction:** session-scoped release for approved metrics, with manual and explicit batch release retained.

## Demo: a Windows machine with network problems

This example was executed against the project's **synthetic test device**. No real endpoint or employee information was used.

| Diagnostic finding | Synthetic result |
|---|---|
| Active adapters | 1 |
| IPv4 addresses | 1 |
| Default routes | 1 |
| DNS servers | 0 |
| Proxy configured | No |

**Interpretation:** missing DNS configuration is a possible contributor, not a confirmed root cause. The next step is to verify name resolution and network reachability. A repair request remains pending until explicitly authorized.

[See the actual sanitized mock-gateway output and a second case →](demo.md)

## Testing and lessons learned

| Validation | Result |
|---|---|
| Automated tests run | 49 |
| Passed | 48 |
| Skipped | 1 |
| Synthetic diagnostics | Returned validated metrics |
| Synthetic repair request | Remained pending |

The skipped test requires a local Unix socket capability unavailable in the test environment. Live production deployment, end-to-end remote access and broader enterprise acceptance are separate validation milestones. [Read the validation notes →](validation.md)

One important lesson: **automating data collection is not the same as automating safe diagnosis.** I found that repeated approvals can undermine the usefulness of the workflow, so I iterated toward limited, session-level authorization with separate repair approval and auditable decisions.

## Project status

A working proof of concept, not a production remote-management platform. This public-facing portfolio contains an architecture overview, synthetic demonstration and validation summary only. Operational source, real infrastructure details, credentials, actual logs and deployment configurations are intentionally excluded.
