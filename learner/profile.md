# Learner Profile

## Background

Software engineer for 12 years: full stack weighted toward backend, including
infrastructure and IaC. 8 years of platform work, 6 in architecture. Has defended
architectures to security review, owned compliance requirements, and presented technical
decisions to executives.

Hands-on Claude: daily Claude Code user; for the past 6–8 months has used Claude to build,
review, and release all of their production code. Has built and modified simple MCP
servers, skills, and plugins. Has built nothing with the Agent SDK or the Claude API
directly, and has not built production agent workflows for anyone but themself.

Self-reported weak areas: enterprise integration, evals/testing (weakest), and governance
and compliance.

Prefers pace over depth, in sessions that allow multitasking with 15–30 minute periods of
focus.

## Exam targets

| Exam | Target date | Status |
|---|---|---|
| Architect — Foundations (CCAR-F) | Likely week of 2026-12-14 (not yet scheduled) | Not attempted |
| Architect — Professional (CCAR-P) | After 2026-12-07, guide v1.1 (not yet scheduled) | Not attempted |

## Progress

| Tier | Sessions | Complete |
|---|---|---|
| Tier 1 — Foundations breadth | 18 + 4 interleaved drills | 1 |
| Tier 2 — Foundations hardening | 4 + gate | 0 |
| Tier 3 — Professional breadth | 16 | 0 |
| Tier 4 — Professional capstones | 4 + gate | 0 |

**Next:** Session 2 — Task Decomposition: Fixed Pipelines vs. Adaptive Plans (F1)

## Topic mastery

| Topic | Domain | Score | Last assessed |
|---|---|---|---|
| Agentic loop, `stop_reason`, primary stop vs. backstop | F1 (1.1) | 3 | 2026-12-01 |

## Review queue

| Topic | Domain | Score | Due at session | Times reviewed |
|---|---|---|---|---|
| *(populated when a topic scores ≤2)* | | | | |

## Mock exam history

| Date | Exam | Scaled score | Pass | Weakest domains |
|---|---|---|---|---|
| *(populated after each mock)* | | | | |

## Recurring strengths

[Populated over time]

## Recurring gaps

[Populated over time]

## Distractor patterns

[The systematic wrong-answer biases seen across sessions — e.g. "defaults to the most
capable model when a cost constraint should dominate", "prefers more agent autonomy
than the scenario justifies". These are exam risks; drills should target them directly.]

## Carried-forward open questions

[Populated over time]

## Instructor corrections

Standing rules for the instructor, earned from logged errors. Everything above
`## Session log` is loaded every session; everything below it is not, which is why these
live here. **Keep this section bounded** — a few durable rules, not an incident log. The
full history stays in git and in the session logs below. Add a rule only when an error
recurs or a graded miss is voided; fold a new instance into the existing rule rather than
appending a new bullet.

- **Pace over depth, in chunks.** The learner asked for pace and multitasks; run each
  session as 15–30 minute focus blocks with a natural stopping point between them, and
  keep checks short. This overrides `TUTORIAL.md`'s default "don't compress for pace"
  for this learner, but never at the cost of the item gates or the distractor autopsy.
- **Explicit language, no shorthand.** Name the component and the mechanism literally
  (e.g. "a harness design bug where the turn limit ends every run because no completion
  criterion exists"). No metaphors or compressed phrases ("the ceiling is the plan", "the
  trap answer", "three shapes break a lazy loop"). When naming an exam distractor, say
  what the option claims and why it is wrong.
- **Teach from the source, not from paraphrase or memory.** Quote a definition in the
  source's own words before glossing it, and check API shapes (roles, fields, enums)
  against live docs before teaching them — a narrowed gloss voided a graded check, and an
  out-of-date claim about message roles had to be retracted.
- **Shuffle application exercises.** When the learner applies a table (decision rows,
  properties, traps) to a list of scenarios, shuffle the scenario order so scenario *n*
  does not map to row *n*. Matching order gives the answers away.

## Session log

[Sessions appended here until the log passes ~12 entries, then split to learner/sessions/]

### The Agentic Loop and `stop_reason` — F1 · 2026-12-01

**Covered:** The agentic loop end to end (request → response → harness executes tools →
`tool_result` appended → repeat until `end_turn`), the three properties of an agentic
system, harness vs. model, every `stop_reason` value, primary stop vs. backstop
(`max_turns` / `max_budget_usd` → `error_max_turns` / `error_max_budget_usd`), harness-side
escalation on abnormal exit, and the decision table. Learner-requested detour: a full
walkthrough of the Agent SDK (`query()`, `ClaudeAgentOptions`, the message stream,
`ResultMessage`) and the Messages API wire format (parallel tool use, `tool_result`
placement rules, the three message roles including mid-conversation `system` messages).
Running example: the learner's own multi-flight production release skill.

**Drill result:** 4/4 correct (1C 2AD 3B 4D)

**Strengths:** Diagnosed harness faults over model or prompt fixes on every item.
Identified unprompted that the release skill's HITL-on-failure gate is model-decided
(skill = prompt) and therefore probabilistic. Decision-table application 6/6, including
proportionality (data loss → human approval) and handoff on abnormal exit. Asked precise
clarifying questions that exposed two instructor errors.

**Gaps / needs reinforcement:** Initially conflated `stop_reason` with tool-result
content ("end_turn would return in_progress then failed"); corrected in-session — card
D-001. Held a wrong model of `max_turns` counting (thought one turn spans a tool round
trip; it is one model response) — card D-002. Called backstop limits "stop_reasons"
(they are `ResultMessage` subtypes, not API values).

**Distractor patterns:** No misses in the drill. Instructor *inference*, not stated by the
learner: a lean toward deterministic controls, drawn from their release skill (scripted
GH-API checks, allowlisted k8s scripts, YAML ordering) and their unprompted point that a
skill's HITL gate is only probabilistic. That lean is usually right, so the live risk is a
deterministic control aimed at the symptom or out of proportion (a hook blocking
duplicate calls when the data is truncated; a hook gating every billing reply when a tool
description is the fault). Build future items around "correct kind of control, wrong
target or scope".

**Open questions:** None unresolved.

**Doc discrepancies:**
- `prompts/tier1/01-agentic-loop.md` calls `allowedTools` "the harness-side restriction on
  what an agent may call at all". Live Agent SDK docs: `allowed_tools` only auto-approves;
  unlisted tools fall through to `permission_mode` / `can_use_tool`; `disallowed_tools`
  blocks (a bare name removes the tool from context). The CCAR-F guide's framing
  ("allowedTools must include 'Task'") still treats it as the tool configuration. Taught
  the exam framing and flagged the nuance; the prompt file needs a human fix.
- Live Messages API now accepts `role: "system"` messages inside `messages`
  (mid-conversation system messages; stable on current models, not on Sonnet 5). The
  prompt file and CCAR-F guide assume the two-role model plus top-level `system`. Taught
  both; exam answers should assume the classic model.
- Instructor glossed property 2 ("tool use that affects state") as "does more than look
  things up", which made a read-only investigating sub-agent non-agentic. Wrong; the
  graded check item (b) was voided. Consider adding a worked example to the prompt file.
- Drill Q1 stem omitted the link its key depended on (policy routes open disputes to a
  human; disputes are visible only in account history). Learner answered correctly but
  flagged the gap. Item kept as scored; gate 6 should have caught it.

**Notes:** Wants explicit, literal language — no metaphors or compressed phrases (now a
standing rule). Learns best by asking for the underlying wire format/schema; the API
walkthrough detour was high-value and should be expected again in SDK-heavy sessions.
Platform/release-engineering analogies land well (flights, HITL gates, allowlisted
scripts). Session ran in four blocks across two days rather than two.
