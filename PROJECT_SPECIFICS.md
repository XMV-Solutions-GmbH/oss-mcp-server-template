<!--
SPDX-License-Identifier: MIT OR Apache-2.0
SPDX-FileCopyrightText: 2026 XMV Solutions GmbH
SPDX-FileContributor: David Koller <david.koller@xmv.de>
-->

# PROJECT_SPECIFICS.md — `oss-mcp-server-template`

> **Template note.** This repo is itself an OSS *project template*: other MCP-server
> repos are derived from it. The `<PLACEHOLDER>` values below are filled in by each
> *derived* project on its first PR / first published release — in this template repo
> they intentionally stay as placeholders. Delete this note in a derived project once
> the placeholders are replaced.

Project-specific content for `oss-mcp-server-template`. Read after `AGENTS.md` per its
reading order. Everything in here is specific to this repo; the generic agent rules
live in `AGENTS.md` + `ENGINEERING_PRINCIPLES.md` + `PROJECT_MANAGEMENT_PRINCIPLES.md`.

## What this project is

`<PROJECT_NAME>` — one-sentence description.

This repository is an **OSS template for MCP (Model Context Protocol) server projects**.
Other projects derive from it. As a template, its public surface (install script,
README, tool descriptions, error messages) doubles as worked examples that derived
projects copy and adapt.

Full vision and scope in [`docs/app-concept.md`](docs/app-concept.md). Read it before
changing anything that touches the public surface.

## MCP-specific engineering extension (mandatory read)

In addition to the generic baseline, this repo carries a topic-specific extension that
**every agent must read in full** alongside `ENGINEERING_PRINCIPLES.md`:

- **[`ENGINEERING_PRINCIPLES.mcp.md`](ENGINEERING_PRINCIPLES.mcp.md)** — applies to
  MCP-server repos. The server's surface (install script, README, tool descriptions,
  error messages) IS the system prompt of the client AI; a naive-agent harness with
  Eval-Driven Development is how you keep that surface honest; interactive-vs-autonomous
  mode discipline; surface changes are semver-worthy.

Insert this read between item 2 (`ENGINEERING_PRINCIPLES.md`) and item 3
(`PROJECT_MANAGEMENT_PRINCIPLES.md`) of the `AGENTS.md` reading order.

## Project-specific docs

| Doc | Purpose |
|---|---|
| [`docs/app-concept.md`](docs/app-concept.md) | Vision, MVP scope, public surface, Testability section, open questions |
| [`docs/testconcept.md`](docs/testconcept.md) | Per-project instantiation of the three test layers (unit / integration / harness) |
| [`docs/howto-oss.md`](docs/howto-oss.md) | How to derive a new MCP-server project from this template |
| [`docs/proposals/`](docs/proposals/) | RFCs / spike notes / architectural decisions too big for a single issue |
| [`docs/markdown-style.md`](docs/markdown-style.md) | Markdown linting rules — read only when producing or editing Markdown |
| [`README.md`](README.md) | Quickstart for end users |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution flow |
| [`SECURITY.md`](SECURITY.md) | Vulnerability disclosure |
| [`CHANGELOG.md`](CHANGELOG.md) | Keep-a-changelog history |

## Tracker

**GitHub Issues + the repo-bound GitHub Project** at
`https://github.com/<ORG>/<REPO>/issues`. See `ENGINEERING_PRINCIPLES.md` § 2. No
`docs/todo.md` or other markdown TODO files.

Recommended labels: `type:feat` / `type:fix` / `type:chore` / `type:docs` / `type:test`;
`area:<component>`; `priority:p0` / `p1` / `p2`. Add `agent:<tool-name>` (e.g.
`agent:claude`, `agent:codex`) when an AI agent is the executor.

Issue body convention: `## Context`, `## Acceptance criteria` (checkbox list),
`## Out of scope`, `## Links`. Milestones map to releases (`v0.1.0 — MVP`, `v0.2.0`, …).

## Tech stack

<!-- Languages, frameworks, runtimes, package managers, lint/format tooling,
     test frameworks, deployment/distribution surface. -->

- TBD

## Project-specific overrides of the engineering baseline

<!-- Document deviations from ENGINEERING_PRINCIPLES.md here, with the
     paragraph reference and a one-line justification. -->

- **Licensing.** This project is OSS, dual-licensed **MIT OR Apache-2.0**,
  copyright **XMV Solutions GmbH** — this *overrides* the default
  `LicenseRef-XMV-Proprietary` header used by the XMV canonical agent docs
  (`AGENTS.md`, `ENGINEERING_PRINCIPLES.md`, `PROJECT_MANAGEMENT_PRINCIPLES.md`).
  Those canon files remain XMV IP and keep their proprietary header; all other
  source and docs in this repo (pointers, project docs, code) use
  `MIT OR Apache-2.0`. See the License header block below.
- **Initialisation gate (addition).** Beyond the generic gate in `AGENTS.md`, do not
  begin implementation if the repo's **GitHub Project board has not been set up yet** —
  stop and prompt the user.

## License header for new source files

This project's own (non-canon) source and docs are dual-licensed
**MIT OR Apache-2.0**, copyright **XMV Solutions GmbH**. Generic SPDX rules in
`ENGINEERING_PRINCIPLES.md` § 11; concrete examples for this project below.

For Python, Shell, YAML, TOML, and most languages with `#` line comments:

```text
# SPDX-License-Identifier: MIT OR Apache-2.0
# SPDX-FileCopyrightText: <year> XMV Solutions GmbH
# SPDX-FileContributor: <git user.name> <<git user.email>>
```

For languages with `//` line comments (Go, Rust, JS/TS, Java, …):

```text
// SPDX-License-Identifier: MIT OR Apache-2.0
// SPDX-FileCopyrightText: <year> XMV Solutions GmbH
// SPDX-FileContributor: <git user.name> <<git user.email>>
```

For HTML / Markdown:

```html
<!--
SPDX-License-Identifier: MIT OR Apache-2.0
SPDX-FileCopyrightText: <year> XMV Solutions GmbH
SPDX-FileContributor: <name> <<email>>
-->
```

The first `SPDX-FileContributor` line is set when the file is created and is **never
overwritten** — this honours the German *Urheberrecht*. New substantial contributors
append additional lines. The agent populates the line from the current
`git config user.name` / `user.email`.

## Documentation scaling threshold

If `docs/app-concept.md` plus the relevant supporting docs exceed roughly **50k tokens
(~200 KB combined)**, split into a two-level structure:

1. Keep `docs/app-concept.md` as an index — vision, summary, table of contents with
   links.
2. Move thematic deep-dives into `docs/app-concept/*.md` chapters (e.g.
   `architecture.md`, `security.md`, `api-design.md`).

Rationale: AI agents should use ≤1/3 of their context window for project instructions,
leaving room for code and conversation.

## Environments + URLs

<!-- Sandbox / harness / staging / production hostnames, dashboards,
     shared inboxes, mailbox addresses, cluster references. -->

- TBD

## Glossary

<!-- Domain terms specific to this project. -->

- **MCP** — Model Context Protocol; the protocol this template's servers implement.
- **Naive-agent harness** — Eval-Driven-Development harness that exercises the server's
  surface as a client AI would, to keep tool descriptions and errors honest (see
  `ENGINEERING_PRINCIPLES.mcp.md`).
