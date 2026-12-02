# Drill Deck

Spaced-repetition cards built from missed questions and self-flagged shaky concepts.
Closed-book recall practice — see `.agents/TUTORIAL.md` § Drill mode.

Spacing by streak: 0 → 1d · 1 → 3d · 2 → 7d · 3 → 16d · 4+ → 35d · 5 → retired.

**Cards:** 2 active · 0 retired

---

### [D-001] What stop_reason the model returns after a failed tool result
**Domain:** F1 · **Task:** 1.1 · **Added:** 2026-12-01 · **Due:** 2026-12-02 · **Streak:** 0 · **Seen:** 1

**Tests:** whether the learner separates the tool's output (`tool_result` content the
harness sends to the model) from `stop_reason` (the model's signal for why its own
response ended).

**Q:** An Agent SDK agent is releasing a service. Its harness runs the agent's `ci_status`
tool call, and the `tool_result` content it sends back is the string `"failed"`. In its
next response the model writes a complete message telling the operator that CI failed, and the
response contains no `tool_use` blocks. Which `stop_reason` does the Messages API return
on that response?

- A. `"failed"`, because the harness reports the tool's outcome in the next response's stop reason.
- B. `"end_turn"`, because the model reached a natural stopping point and requested no more tools.
- C. `"tool_use"`, because the response directly follows a tool result in the conversation.
- D. `"refusal"`, because the model declined to continue the release after the CI failure.

**A:** B

**Why:** `stop_reason` describes how the model's response ended. A response that requests
no tools and stops naturally ends with `"end_turn"`; the tool's `"failed"` is data the
model read, not a stop reason.

**Distractor tell:** A conflates the two channels: `"failed"` was tool output, and
`stop_reason` only takes a fixed set of values (`end_turn`, `tool_use`, `max_tokens`,
`stop_sequence`, `pause_turn`, `refusal`, `model_context_window_exceeded`). C describes the
previous response, which requested the tool; this response requests none. D confuses a
deliberate stop with `"refusal"`, which marks a safety-classifier intervention, not a
choice to stop work.

---

### [D-002] What counts as one turn for max_turns
**Domain:** F1 · **Task:** 1.1 · **Added:** 2026-12-01 · **Due:** 2026-12-02 · **Streak:** 0 · **Seen:** 1

**Tests:** whether the learner counts Agent SDK turns as model responses (each response
with tool calls is one turn, and the final text-only response is one more), rather than
treating a whole tool round trip plus the answer as one turn.

**Q:** An Agent SDK `query()` runs with `max_turns=1`. The model's first response contains
three `tool_use` blocks. The harness runs all three tools and sends their results back in
one user message. The model would then answer with a text-only response. How does the
run end?

- A. `success`, because one round of tool calls together with its final answer counts as a single turn.
- B. `error_max_turns`, because each of the three tool calls counts as its own turn and exceeds the limit.
- C. `error_max_turns`, because each model response is a turn and the final answer would need a second.
- D. `success`, because `max_turns` counts only responses with tool calls, never the final text answer.

**A:** C

**Why:** One turn is one model response. The response with the three `tool_use` blocks
uses the only turn, so the run stops with `ResultMessage` subtype `error_max_turns` before
the final text response, and `result` is empty.

**Distractor tell:** A is the round-trip misconception: the tool-call response and the
answer are two separate model responses. B overcounts: several `tool_use` blocks in one
response (parallel tool use) share that response's single turn. D contradicts the docs,
which say to count "each turn with tool calls, plus one for the final text-only response".
