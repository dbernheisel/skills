---
name: elixir-conventions
description: |
  Elixir coding conventions and patterns for Phoenix, LiveView, and Ecto
  projects. Use when writing, reviewing, or refactoring Elixir code. Trigger on
  any Elixir, Phoenix, LiveView, Ecto, GenServer, or OTP task. Also use when
  discussing naming conventions, module structure, callback patterns, flaky or
  noisy tests, mocks, or test organization in Elixir projects, when choosing
  between Task, Flow, GenStage, Broadway, Oban or a message broker for
  concurrent or background work, when deciding which indexes a table needs,
  when backfilling or bulk-changing existing row data, and when instrumenting
  code with telemetry events, metrics, or OpenTelemetry tracing. The guidance is
  split by layer so a project only loads what it uses: always read
  references/elixir-conventions.md (core Elixir, OTP); read
  references/testing.md only for ExUnit tests, references/ecto-conventions.md
  only for schemas, changesets or queries, references/migrations.md only for
  migrations, references/telemetry.md only for instrumentation, metrics or
  tracing, and references/phoenix-conventions.md only for routers, LiveViews,
  HEEx, JS hooks or CSS.
---

# Which conventions to read

Read the file for the layer you are working in. Projects without a database or
web layer do not need the Ecto or Phoenix references.

| Working on | Read |
| --- | --- |
| Any code at all | `references/coding-standards.md` |
| Any Elixir at all | `references/elixir-conventions.md` |
| Ecto schemas, changesets, queries | `references/ecto-conventions.md` |
| Ecto migrations | `references/ecto-conventions.md` + `references/migrations.md` |
| Backfilling or bulk-changing row data | `references/migrations.md` — "Data migrations" |
| `:telemetry` events, metrics, OpenTelemetry tracing | `references/telemetry.md` |
| Routers, controllers, LiveViews, HEEx, JS hooks, CSS | `references/phoenix-conventions.md` |
| LiveView tests | `references/phoenix-conventions.md` + `references/testing.md` |
| ExUnit tests | `references/testing.md` |


**ALWAYS look up documentation before writing any implementation.** The Elixir standard library, OTP, and project dependencies already solve many problems — your job is to find the right function, not rewrite it.

**MCP is your primary documentation tool.** If the application uses MCP, then use its runtime MCP tools to get docs, source locations, and introspection tools. Relevant MCPs are phantom_mcp and tidewave.
