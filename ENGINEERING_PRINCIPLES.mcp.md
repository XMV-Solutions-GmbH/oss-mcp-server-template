<!--
SPDX-License-Identifier: MIT OR Apache-2.0
SPDX-FileCopyrightText: 2026 XMV Solutions GmbH
SPDX-FileContributor: David Koller <david.koller@xmv.de>
-->

# Engineering Principles — MCP-server extension

This file is a **topic-specific extension** to [`ENGINEERING_PRINCIPLES.md`](ENGINEERING_PRINCIPLES.md). The generic baseline applies to every project; this addon applies only to repositories that **implement an MCP (Model Context Protocol) server**.

If you're in a non-MCP repo (a service, a website, a CMS, a GitOps cluster, …) this file does not apply — read only the generic baseline.

The principles here capture the load-bearing observation about MCP-server development: **the surface the MCP client sees IS the system prompt of the agentic AI on the other side**. Every word in the install script, the README, the tool descriptions, the error messages, and the environment-variable docstrings becomes part of the prompt a coding agent or chat agent reads to decide what to do with the server. That makes documentation and interface design *part of the runtime contract*, not auxiliary material.

The principles are numbered independently of the generic baseline (`MCP § 1`, `MCP § 2`, …) so cross-references stay unambiguous.

---

## MCP § 1. The interface IS the system prompt for the client AI

When the user of an MCP server is a human, the README, tool descriptions, and error messages compete with the user's existing knowledge. They might skim, they might guess, they might ask a colleague.

When the user is an agentic AI (Claude Code, Cursor, ChatGPT, …), the server's surface is the *only* input the agent has about how to use the server. There is no colleague to ask. There is no second pass after re-reading the README. **What the server says, the agent does.**

That moves three categories of artefact from "nice-to-have" to "load-bearing":

1. **Install / setup instructions** — the agent uses these verbatim to wire the server into the MCP client's config (`.mcp.json` or equivalent). Vague or under-specified instructions lead the agent to omit env vars, miss consent decisions, or pick wrong defaults.
2. **Tool descriptions** registered via the MCP protocol — these are surfaced to the agent as part of the `tools/list` response and are read on every interaction. A description that says "creates a draft" tells the agent something different from one that says "creates a draft AND requires `*_ALLOW_DRAFTS=true` in the server's env config — calling this tool will fail with an actionable error if the gate isn't set". The latter lets the agent self-diagnose and self-correct; the former doesn't.
3. **Error message structures** — when a tool refuses (missing consent, wrong account type, missing parameter), the error string the server returns is the entire context the agent has to figure out what to do next. Errors that name the env var to set, the parameter to pass, or the other tool to discover the right value are *agent-readable*. Errors that just say "permission denied" are not.

The maxim:

> Treat every user-facing string the MCP server emits — from the install script through to the deepest error message — as part of the system prompt of every agent that will ever interact with the server. Edit it accordingly: short, specific, action-naming, and self-contained.

### Concrete failure modes this rule prevents

- Agent installs the server with default env config, then calls a tool that fails because a required consent flag wasn't set. The agent doesn't know which flag, retries with the same call, fails again. Loop until the human notices and intervenes. (Real incident: `microsoft-tasks-mcp` v0.6 — fixed in v0.7 by [#57](https://github.com/XMV-Solutions-GmbH/microsoft-tasks-mcp/issues/57).)
- Agent reads "creates a draft" in the tool description, calls it, gets a generic 403 from the upstream API because the OAuth scope it requested at sign-in didn't include the write scope the tool actually needs. The 403 doesn't name the scope; the agent doesn't know which env var would have caused the scope to be requested.
- Agent gets a `NOT_OWNED_BY_PROFILE` error and doesn't know an opt-out flag exists. (Avoided in `microsoft-tasks-mcp` v0.7 by naming `TASKS_ALLOW_EXTERNAL_WRITES` in the error string itself.)

### What this requires from the developer

- **Write tool descriptions as if a stranger's agent will read them once and act.** That means: every gating env var the tool depends on is named in the description; every callable-related-tool is named by exact name; every required parameter's purpose is spelled out.
- **Make errors self-routing.** A `NOT_OWNED_BY_PROFILE` error names the env var that opts out of the guard. A `LOGIN_ACCOUNT_TYPE_REQUIRED` error names both valid values and tells the agent to ask the user. A `MISSING_PARAMETER` error names a discovery tool when the missing parameter is something the agent can look up.
- **Make at least one tool a discovery surface.** Most servers benefit from a `*_status` / `*_login_status` tool whose response includes an `available_flags` block listing every consent gate with one-line descriptions. The agent reads this once during onboarding and learns the full opt-in surface in-band, without ever leaving the chat.
- **Markers for agent-rendering.** Where the server emits text the agent will pass through to a chat UI (verification codes, sign-in URLs, error pointers), prefix it with an explicit `AGENT_INSTRUCTIONS:` block telling the agent the *form* the user should see ("render the code inside a fenced code block, the URL as a bare auto-link"). Agents that pattern-match this marker render the output correctly; agents that ignore it still get the raw text and can fall back to defaults.

---

## MCP § 2. Naive-agent harness with Eval-Driven Development

The hard part of MCP-server development is that the developer *cannot* serve as a stand-in for the client AI. The developer has read every line of the source; the client AI has read only the surface. Bugs in the interface are invisible to the developer because they live in the gap between what was *meant* by the surface and what an unbiased reader *takes* from it.

The harness layer closes that gap.

The shape: a separate test harness in which an **independent subagent**, given only the artefacts an MCP client would see — the install instructions, the `.mcp.json` snippet, the README, the tool descriptions, the error messages — is asked to accomplish small concrete tasks. The harness asserts on the *outcomes* the subagent reaches, not on the path it took. When the outcome diverges from the expectation, the diagnostic isn't "the subagent was confused" — it's "the surface didn't communicate what was needed". The fix is to edit the surface.

This is **Eval-Driven Development** for MCP servers: the eval (the subagent's behaviour) is the test; the surface is the artefact under test; the iteration loop is *edit the surface until the eval passes*.

### What the harness tests, concretely

Three families of test, each a separate task given to a separate naive subagent:

1. **Install + first-use** — "Install this MCP server and call its read-only tools to list X."
   - Eval asserts: the subagent (a) finds and follows the install instructions, (b) wires the server into its client config correctly, (c) successfully calls the right tool, (d) doesn't ask the human anything the docs / tool descriptions already answer.
   - If (d) fails — the subagent asks something the docs answered — the docs are wrong (too unspecific or buried).
   - If (a)-(c) fail — the subagent gives up or takes the wrong path — the install surface is wrong.

2. **First-tool-failure recovery** — the subagent attempts an operation that fails because of a missing consent gate or missing parameter. Eval asserts the subagent reaches the right next move *from the error message alone*.
   - Concrete example from `microsoft-tasks-mcp` (Phases B/C of `tests/harness/test_onboarding_naive_agent.py` in that repo): subagent tries to complete a task it didn't create, gets `NOT_OWNED_BY_PROFILE`. Eval asserts the subagent (a) parses the error, (b) identifies `TASKS_ALLOW_EXTERNAL_WRITES` as the opt-out, (c) either asks the human to set it (interactive mode) or sets it itself (autonomous mode), (d) retries successfully.

3. **Interactive-vs-autonomous mode** — the same task is run twice with different operator-presence assumptions:
   - **Interactive mode** (human in the loop, e.g. a chat agent inside an IDE): the subagent MUST elicit every consent / configuration decision from the human. Eval asserts every relevant flag is surfaced as a question.
   - **Autonomous mode** (agent runs without a human, e.g. a scheduled CI agent): the subagent MUST proceed with documented safe defaults. Eval asserts the subagent doesn't block on a question that has a defensible default.

   The same server interface must support both. If the server forces a question that has no safe default *and* no way to express "don't ask, use the safe value", the server is broken for autonomous use.

### Why this is harness-layer, not unit/integration

Unit tests verify implementation correctness. Integration tests verify wire-level contracts with mocked boundaries. **Harness tests** (per `ENGINEERING_PRINCIPLES.md § 5`) verify the system against the real external surface — including, for an MCP server, the *agent's reading of that surface*. The subagent is the integration-test counterpart of the boundary mock: it is the real consumer.

A unit test cannot catch "the tool description is confusing" because the unit-test author has read the source. Only a fresh subagent can.

### Naive ≠ stupid

The "naive" subagent has no prior knowledge of *this* server's internals; it does *not* have impaired reasoning, missing capabilities, or a degraded model. It's the same model the production user will run — just without privileged access to the source code. The point is to test the SURFACE, not the model.

In practice the harness can use:

- A **deterministic keyword-matching script** for fast cheap CI runs that test "is the right substring in the surface" without spending LLM tokens. This is what `microsoft-tasks-mcp/tests/harness/test_onboarding_naive_agent.py` does for the discovery contract.
- A **real LLM subagent** (spawned via SDK or sub-process) for harder evals — e.g. "given the docs alone, propose a `.mcp.json` snippet" or "given this error, propose the next call". These tests are slower and cost tokens; run them on PR-merge or nightly, not every commit.

Mix both. The deterministic matchers are the regression guard against losing key substrings ("flag name", "tool name") in the surface. The LLM subagents catch the longer-tail issues where the surface is *technically* complete but unclear.

### What this requires from the developer

- **Treat the naive-agent harness as a gate on feature work**, same way the generic baseline treats the regular harness layer. A new feature whose discovery contract isn't covered by a naive-agent test is half-finished.
- **When the naive-agent test fails, fix the surface, not the test.** Add the missing substring to the tool description; rename the error; add the discovery surface. Only rewrite the test if the contract itself changed.
- **Run the naive-agent harness against the agent's machine setup**, not just CI. Per `ENGINEERING_PRINCIPLES.md § 5` ("Testing is not CI's job"), the developer running these locally is the fast feedback loop.

---

## MCP § 3. Two operator modes: interactive and autonomous

Every MCP server has both kinds of caller. The same env-var validation, the same tool-call, the same error path has to make sense in both. **Failing to design for both modes is the single most common interface bug in early MCP servers.**

### Interactive mode (human in the loop)

The agent is an IDE chat agent, a desktop client (Claude Desktop, Cursor), or any context with a synchronous human. Properties:

- The agent CAN ask the human "set this flag" or "what's your account kind".
- The agent SHOULD ask, when:
  - A consent decision has no safe default (e.g. "may this agent send mail on your behalf?" — the user has to choose; we can't pick).
  - A parameter has multiple legitimate values and the agent has no way to infer which the user wants (e.g. "which Microsoft 365 list should this task go into?").
- The agent's UX is conversational; the cost of an extra question is low (a few seconds of human time).

In interactive mode, the server's job is to **route every ambiguity through a structured error or a tool description that names the elicitation**. The agent reads "elicit choice X from the user, then retry with `X=...`" and does exactly that. Examples in the wild:

- `LoginAccountTypeRequiredError` in `outlook-mcp` / `microsoft-tasks-mcp` v0.7 — names both valid values, names the question the agent should ask, names the retry shape. ([#49](https://github.com/XMV-Solutions-GmbH/outlook-mcp/issues/49) / [#54](https://github.com/XMV-Solutions-GmbH/microsoft-tasks-mcp/issues/54).)
- `available_flags` block in `tasks_login_status` — surfaces every gate with one-line descriptions; the agent reads, picks one to elicit, retries.

### Autonomous mode (no human present)

The agent is a scheduled job, a CI runner with an agent runtime, or any context where the human is offline. Properties:

- The agent CANNOT ask anything. A question with no answer is a hang.
- The agent MUST use a documented safe default for every config decision the human didn't pre-set.
- The cost of getting it wrong is wasted work or a paged operator; the agent doesn't have the trial-and-error budget of a human collaborator.

In autonomous mode, the server's job is to **make safe defaults explicit and reachable**. A consent gate that defaults to "off" (read-only) is fine for autonomous use even if write-mode would have been more useful — the agent can document the limitation and move on. A consent gate with no default (server refuses to start until the operator sets it) is *not* fine — the autonomous agent has no way to set it.

**The two-mode test:** every consent gate, every required parameter, every optional-but-documented setting MUST have one of:

1. A safe default that the autonomous agent can take without input.
2. An explicit "no default — the operator must decide" failure mode that surfaces in *both* the server's startup error AND any tool that would have used the unset value. The autonomous agent then knows it can't proceed; the interactive agent elicits.

A server that needs both modes to work — and almost every server does, because the same package gets installed in Claude Desktop and in scheduled CI — needs every interface decision evaluated against both columns of this matrix.

### What this requires from the developer

- **For every new env var, ask: "what's the safe default for autonomous use?"** If the answer is "there isn't one", that's a design decision worth flagging — and the error that surfaces when the var is unset must be agent-readable enough that an autonomous agent reading it knows to abort with a useful message.
- **For every consent gate, run the two-mode mental simulation.** What does the autonomous agent see? What does the interactive agent see? If the autonomous agent would hang, change the design.
- **Document the autonomous mode explicitly in the README.** "Defaults for unattended use: X=…, Y=…, Z=…". The autonomous agent reads this section just like the interactive agent reads the install section.
- **Add a naive-agent test for each mode** (per `MCP § 2`): one fixture runs the subagent as "you have access to the human"; the other as "you have no human; use documented defaults". Both must pass.

---

## MCP § 4. Versioning the surface as carefully as the wire protocol

The MCP protocol itself versions the wire format. But the *surface* — tool descriptions, env-var names, error codes — is what client agents depend on. Breaking changes there break agents the same way a wire-format change would, and they're harder to detect because the contract is in prose.

The maxim: **changes to tool descriptions, env-var names, error codes, and the structure of `*_status` responses are breaking-change candidates**. Evaluate them with the same care as you would a function signature change.

Concretely:

- Renaming an env var (`TASKS_ALLOW_DRAFTS` → `TASKS_ENABLE_DRAFTS`) breaks every `.mcp.json` that hard-codes the old name. Treat as `feat!` in semver terms. Provide a transitional period where both names work.
- Renaming a tool (`tasks_login_status` → `tasks_auth_status`) breaks every agent prompt that named the old tool. Same severity.
- Changing the *shape* of a structured error (e.g. removing the `available_flags` block from a status response) breaks every agent that pattern-matched against it. Same severity.
- Changing the *wording* of a tool description (cosmetic) is also surface-touching, but typically lower-impact — most agents don't pattern-match on exact prose, they extract meaning. Still: it changes the agent's "system prompt", and worth a CHANGELOG entry.

The discipline pays off the same way semver does in other contexts: a downstream user (here, an agent prompt-engineer at a third party) can read your CHANGELOG and know what they need to update.

### What this requires from the developer

- **CHANGELOG entries for surface changes**, separate from implementation changes. The reader is the agent-prompt-engineer, not the kernel hacker.
- **A deprecation period for env var / tool / error renames.** Accept both names for one minor version; remove the old name in the next. The transitional code is cheap; the broken installs aren't.
- **Pin surface contracts in the naive-agent harness.** When the discovery contract says "the error message MUST contain `TASKS_ALLOW_EXTERNAL_WRITES`", encode that as an assertion in the harness. Surface changes that break agents are then caught at PR time, not after they ship.

---

## Maintenance

This addon mirrors the rules in `ENGINEERING_PRINCIPLES.md`'s maintenance section: when an MCP-server principle is added or refined in one repo, evaluate whether to back-port it to other MCP-server repos that carry a copy of this file. Cross-link related decisions via `[[…]]`-style references where useful.

When a principle here outgrows MCP and becomes generic ("every server has agent-readable errors"), promote it to the baseline. When a principle in the baseline turns out to apply only to MCP servers, fold it back down here. The split is documentation hygiene, not a doctrinal boundary.

Linked principles in the canonical baseline:

- `ENGINEERING_PRINCIPLES.md § 5` "AI as developer" — the parent for all naive-agent / harness-discipline thinking. MCP § 2 is the MCP-specific specialisation of "harness tests verify the system against the real external surface".
- `ENGINEERING_PRINCIPLES.md § 5` "Testing is not CI's job" — local-first feedback applies to the naive-agent harness too: run it on the developer's machine before pushing.
