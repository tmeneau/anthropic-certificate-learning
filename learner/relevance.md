# Domain Relevance

Read this at the start of every session to calibrate depth, examples, and emphasis.
Ratings: HIGH, MED, LOW. Relevance affects *depth and drill difficulty*, never whether a
session runs — exam weight decides that (see `BLUEPRINT.md`).

---

## Learner context

A senior engineer with 12 years across the stack (backend-heavy, with infrastructure and
IaC), 8 years of platform work and 6 in architecture, who has defended designs to security
review, owned compliance requirements, and briefed executives. Their Claude experience is
deep but narrow: they use Claude Code daily and have shipped all their production code
through it for 6–8 months, and have built simple MCP servers, skills, and plugins — but
they have never written against the Agent SDK or the Claude API, so the agentic loop,
`stop_reason`, tool-use plumbing, and context management are concepts they have watched
Claude Code do rather than built themselves. Pitch explanations at an architect: skip
general software-engineering background and connect mechanisms to platform patterns they
already know (retries, idempotency, IaC drift, policy-as-code), but don't assume API-level
familiarity. They self-report enterprise integration, evals/testing (weakest), and
governance/compliance as weak. They want pace over depth, in sessions they can multitask
through with 15–30 minute periods of focus, so keep blocks tight and checks short. Exams
are not yet scheduled: Foundations is likely the week of 2026-12-14, roughly four weeks
out, and Professional after 2026-12-07 on guide v1.1 — so Foundations time is short
relative to the 27 slots before `GATE-F`, and compression matters.

## Rating rationale

Every rating carries a *why*. A HIGH with no reason behind it decays into "go slower on
everything"; the rationale is what lets an agent tell an unfamiliar domain (needs
teaching) from a weak one (needs drilling) from a high-stakes one (needs both).

### Foundations (CCAR-F)

| Domain | Weight | Relevance | Rationale |
|---|---|---|---|
| F1 Agentic Architecture & Orchestration | 27% | HIGH | Largest domain; every scenario touches it. Has never built a loop directly — knows it only from watching Claude Code |
| F2 Tool Design & MCP Integration | 18% | HIGH | ≥18% weight. Has built simple MCP servers, so MCP basics will land quickly, but tool-interface design and error contracts at the API level are unfamiliar |
| F3 Claude Code Configuration & Workflows | 20% | HIGH | ≥18% weight. Daily Claude Code use is real strength — expect fast progress — but exam items test configuration specifics (hierarchy, scoping, CI) that daily use doesn't force; drill hard rather than teach long |
| F4 Prompt Engineering & Structured Output | 20% | HIGH | ≥18% weight. No API work, so structured output via tool use, schemas, and batch processing are unfamiliar |
| F5 Context Management & Reliability | 15% | HIGH | Below 18%, but context management and error propagation are API/SDK-level mechanics they haven't built; unfamiliar argues HIGH |

### Professional (CCAR-P)

| Domain | Weight | Relevance | Rationale |
|---|---|---|---|
| P1 Solution Design and Architecture | 18% | HIGH | ≥18% weight. Strong architecture background will carry the judgment; the Claude-specific parts (runtime and surface selection, delegation) are new |
| P2 Claude Models, Prompting, and Context Engineering | 13% | MED | No API-level prompting or context work, but heavy practical prompting through Claude Code |
| P3 Integration | 21% | HIGH | Largest Professional domain, and enterprise integration is a self-reported weak area |
| P4 Evaluation, Testing, and Optimization | 17% | HIGH | Self-reported weakest area; never operated an eval suite for an LLM system |
| P5 Governance, Safety, and Risk Management | 16% | HIGH | Self-reported weak area, and absent from Foundations entirely |
| P6 Stakeholder Communication and Lifecycle Management | 7% | MED | Has defended architectures to security and executives — real experience — but the Claude-specific parts (ADRs that don't overstate model certainty, handoff packages) still need drilling; low weight |
| P7 Developer Productivity and Operational Enablement | 8% | MED | Daily Claude Code and plugin/skill authoring is relevant depth, but only for personal use — org-wide distribution, managed settings, and unattended permission modes are untested |
