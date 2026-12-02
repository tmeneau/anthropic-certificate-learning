# Glossary of Terms

Running index of every term introduced across completed sessions (Tier 1 · 1).

**How to use this file:** most definitions are one line — enough to jog recall, not to
teach. Load-bearing terms that needed reinforcement carry a fuller entry (mechanism, why
it matters, where it breaks, how the exam tests it). Acronyms always list their full name.

`Domain` = exam domain code (F1–F5, P1–P7). `Source` = session that introduced it
(`T1-04` = `prompts/tier1/04-*.md`).

---

## 1. Agentic Architecture

| Term | Definition | Domain | Source |
|---|---|---|---|
| Agentic loop | Repeat: send conversation + tools to the model → model responds → harness runs any requested tools and appends their results → send again, until the model returns `end_turn`. The guide calls it "the agentic loop lifecycle" | F1 | T1-01 |
| Three properties of an agentic system | Autonomy over control flow (model picks the next step), tool use that affects state, and iteration on observed results. Practical test: does the model choose its next step based on the last result? Read-only investigation still qualifies | F1 | T1-01 |
| Workflow (vs. agent) | A fixed sequence of steps decided in code, even if several steps call a model. Correct when the number and order of steps are known in advance | F1 | T1-01 |
| **Harness** | Everything around the model: the tools and their descriptions, permissions, how context is assembled into each request, stop conditions and limits, and escalation routing. Claude Code and the Agent SDK are harnesses. Why it matters: most agent failures are harness faults (a misleading tool description, a missing completion condition, a truncated tool result), so the exam's correct answer is usually a harness change. The standard wrong answers are "use a stronger model", "prompt it better", and "give it more autonomy" | F1 | T1-01 |
| **Primary stop vs. backstop** | Primary stop: the model returns `stop_reason: "end_turn"` because the task is complete — the designed way a loop ends. Backstop: a harness limit (`max_turns`, `max_budget_usd`) that ends a run whether or not it finished, to catch failures. Where it breaks: if runs routinely end at the backstop, the harness has no working completion path (no defined "done", or waiting implemented as model iterations); the fix is to define completion, not raise the limit. Every backstop hit is an abnormal exit that the harness escalates | F1 | T1-01 |
| Escalation / handoff | On any abnormal exit (limit hit, repeated tool failure, refusal), the harness — in code, not the model — routes the case to a human with the state needed to resume: IDs, what was done, what failed, `session_id` | F1 | T1-01 |
| HITL (Human-in-the-loop) gate | A point where a human must approve before the agent proceeds. Enforced only if the harness blocks the action (permission rule, hook, tool code); a prompt or skill instruction to "stop and ask" is followed probabilistically | F1 | T1-01 |

## 2. Claude API and Agent SDK

| Term | Definition | Domain | Source |
|---|---|---|---|
| Messages API (`POST /v1/messages`) | The stateless HTTP endpoint the harness calls each loop iteration. Each request carries the whole conversation; the response is one assistant message with content blocks and a `stop_reason` | F1 | T1-01 |
| **`stop_reason`** | The API's reason the model's response ended. `end_turn`: natural stop, task done. `tool_use`: run the requested tools and continue. `max_tokens`: output truncated — not done. `stop_sequence`: a custom stop string matched. `pause_turn`: a server tool paused a long turn; resend to continue. `refusal`: a safety classifier intervened. `model_context_window_exceeded`: context full. Where it breaks: harnesses that treat any text as "done" (text often accompanies `tool_use`), search the text for "done", or treat `max_tokens` as completion. It is never the tool's output — tool output travels in `tool_result` content | F1 | T1-01 |
| Content block | One element of a message's `content` array: `text`, `thinking`, `tool_use`, `tool_result`, and others | F1 | T1-01 |
| `tool_use` block | Model's request to run a tool: `{id, name, input}` | F1 | T1-01 |
| `tool_result` block | Harness's answer to one `tool_use`: `{tool_use_id, content, is_error}`. Every `tool_use` needs one, including calls the harness skipped (`is_error: true`) | F1 | T1-01 |
| `tool_use_id` | Links a `tool_result` to the `tool_use` it answers | F1 | T1-01 |
| `is_error` | Flag on a `tool_result` marking the call as failed, so the model can react (retry, change approach, escalate) | F1 | T1-01 |
| Parallel tool use | Official term for the model requesting several tools in one response. Says nothing about execution: the harness may run them concurrently, sequentially, or mixed. All results go back in one user message, `tool_result` blocks first, nothing between the call message and the results message. Disable with `disable_parallel_tool_use` | F1 | T1-01 |
| `tool_choice` | Request field controlling tool use: `auto` (default), `any` (must call some tool), `tool` + `name` (must call that tool), `none` | F1 | T1-01 |
| **Message roles (`user`, `assistant`, `system`)** | `assistant` = content the model generated, copied back unchanged on each request. `user` = everything sent to the model from the harness side, not only human input: prompts, `tool_result` blocks, harness-added text. `system` = operator instructions: the top-level `system` field, or (on current models except Sonnet 5) a mid-conversation `role: "system"` message. Why it matters: the role marks which side of the conversation and what authority content has, not who wrote it; untrusted third-party content belongs only in `tool_result` blocks. Exam (CCAR-F v1.0) assumes the classic model: top-level `system` + alternating `user`/`assistant` | F1 | T1-01 |
| Mid-conversation system message | A `{"role": "system"}` message appended inside `messages`. Adds operator-level instructions partway through without invalidating the prompt cache. Cannot be first or sit between a `tool_use` and its `tool_result`; never put untrusted content in it. On Sonnet 5.5 / Haiku 5.5, relay a user's mid-task input as a `text` block after the `tool_result` blocks instead | F1 | T1-01 |
| Prompt caching (prefix match) | Caches the request prefix in order `tools` → `system` → `messages`; any byte change early in the prefix misses the cache for everything after it | F1 | T1-01 |
| Claude Agent SDK | Library (Python/TypeScript) that runs the Claude Code harness for your app: `query()` spawns the Claude Code CLI and streams typed messages back | F1 | T1-01 |
| `query()` / `ClaudeSDKClient` | `query()`: one-shot call returning an async stream of messages, new session each call unless resumed. `ClaudeSDKClient`: stateful multi-turn client | F1 | T1-01 |
| `ClaudeAgentOptions` | SDK configuration object: tools, permissions, limits, system prompt, MCP servers, hooks, subagents, sessions | F1 | T1-01 |
| `allowed_tools` / `allowedTools` | Tools that run without a permission prompt. Does not restrict the agent to them; unlisted tools fall through to `permission_mode` and `can_use_tool`. (The exam guide still frames it as the agent's tool configuration) | F1 | T1-01 |
| `disallowed_tools` / `disallowedTools` | Tools to deny. A bare name removes the tool from context; a scoped rule (`Bash(rm *)`) denies matching calls in every mode | F1 | T1-01 |
| `permission_mode` | How much approval tool calls need: `default`, `acceptEdits`, `plan`, `dontAsk`, `bypassPermissions`, `auto` | F1 | T1-01 |
| **`max_turns` / `maxTurns` (turn)** | SDK backstop on model responses. One turn = one model response: each response with tool calls counts once (however many `tool_use` blocks it holds), plus one for the final text-only response. A task needing one tool round therefore needs `max_turns ≥ 2`. Hitting it ends the run with `error_max_turns` and no `result`. Note "turn" in `end_turn` means the assistant's whole conversational turn, which can span many responses | F1 | T1-01 |
| `max_budget_usd` / `maxBudgetUsd` | SDK backstop on spend; checked after each response, so it can overshoot by about one response. Hitting it gives `error_max_budget_usd` | F1 | T1-01 |
| SDK message stream | `SystemMessage` (lifecycle: `init`, `compact_boundary`, …), `AssistantMessage` (one per content block, carries `stop_reason`), `UserMessage` (tool results going back), `ResultMessage` (end of run) | F1 | T1-01 |
| `ResultMessage` | Final SDK message. `subtype`: `success`, `error_max_turns`, `error_max_budget_usd`, `error_during_execution`, `error_max_structured_output_retries`. `result` text only on `success`; `session_id`, cost and usage on every subtype | F1 | T1-01 |
| `session_id` | Identifier of an SDK session; save it from every `ResultMessage` so a failed or limited run can be resumed or handed off | F1 | T1-01 |
| Indirect prompt injection | Malicious instructions arriving through content the agent reads (tool results, documents, web pages), as opposed to the user's own input | F1 | T1-01 |
