# Telemetry and OpenTelemetry conventions

Load this when instrumenting code, adding metrics, tracing a request across
services, or reviewing anything that emits `:telemetry` events or OTel spans.

## The two layers, and why they are separate

They are not competing choices. They stack:

| Layer | What it is | Who it is for |
| --- | --- | --- |
| `:telemetry` | In-process, synchronous pub/sub for instrumentation points | Your app and every BEAM library |
| `telemetry_metrics` + a reporter | Aggregates those events into counters/summaries | Prometheus, StatsD, `LiveDashboard` |
| OpenTelemetry | Wire format, span tree, and cross-service context propagation | Your tracing backend (Honeycomb, Jaeger, Datadog) |

**Emit `:telemetry`; bridge to OpenTelemetry at the edge.** Library and context
code should never call `OpenTelemetry.Tracer` directly — that hard-codes a
vendor stack into code that has no business knowing about one. Emit an event,
and let an `OpentelemetryX`-style bridge (or your own handler attached in
`Application.start/2`) turn it into a span.

Direct `Tracer` calls are fine in one place: the application's own edge/service
layer, where you already own the tracing decision and need a span shape that no
event pair expresses.

## Emitting `:telemetry` events

### Naming

Event names are a list of atoms, prefixed by the OTP app, ordered
coarse-to-fine: `[:my_app, :subsystem, :action, :phase]`.

- Use the app name as the first segment always. `[:my_app, :cache, :miss]`, not `[:cache, :miss]`.
- Use singular nouns for the subsystem: `[:my_app, :session, :dropped]`.
- Phases for spans are exactly `:start`, `:stop`, `:exception` — do not invent `:done` or `:error`.
- **Never** build an event name dynamically from runtime data
  (`[:my_app, :job, String.to_atom(name)]`). It leaks atoms and makes handlers
  unattachable. Variable parts go in metadata.

### Measurements vs metadata

The split is not stylistic — reporters aggregate measurements and group by
metadata.

- **Measurements**: numbers only. Durations in `:native` units, counts, byte sizes.
- **Metadata**: everything you want to filter or group by — ids, names, statuses, the struct itself.

```elixir
:telemetry.execute(
  [:my_app, :cache, :miss],
  %{count: 1},
  %{key: key, region: region}
)
```

**Never** put unbounded-cardinality values (raw user ids, full URLs with ids,
request bodies) in metadata that a metrics reporter will use as a tag — that is
how a Prometheus instance runs out of memory. Unbounded values are fine in
metadata consumed only by tracing, where high cardinality is the point.

### Spans

Use `:telemetry.span/3` rather than hand-writing `:start`/`:stop` pairs. It
emits `:exception` correctly on a raise and computes the duration for you:

```elixir
:telemetry.span([:my_app, :report, :render], %{report_id: report.id}, fn ->
  result = do_render(report)
  {result, %{rows: length(result.rows)}}
end)
```

The second element of the returned tuple is metadata *merged into the `:stop`
event only* — use it for facts you only learn after the work runs.

Hand-rolled `:start`/`:stop` pairs are acceptable only when the two ends are in
different processes or callbacks (a GenServer that starts work in
`handle_call` and finishes it in `handle_info`), where a single closure cannot
span both.

### Where to emit

- Emit at **boundaries** — context function entry/exit, external API calls, queue
  hand-offs, cache lookups. Not inside tight loops.
- Emit **unconditionally**. `:telemetry.execute/3` with no attached handlers is
  a single ETS lookup; do not guard it with config flags.
- Document every event your app emits in the module's `@moduledoc` — name,
  measurements, metadata. An undocumented event is an unusable one.

## Attaching handlers

- Attach in `Application.start/2`, before the supervisor starts, in one place
  (a `MyApp.Telemetry` module) — not scattered across the modules being observed.
- **Always** use a named function capture: `&MyApp.Telemetry.handle_event/4`.
  An anonymous fn or a local capture (`&handle_event/4`) makes `:telemetry` log
  a performance-penalty warning, and cannot survive a hot code upgrade.
- Handlers run **synchronously in the emitting process**. A handler that does
  I/O, calls a GenServer, or raises is now a latency and failure source in the
  hot path. Keep them to: compute, then `send` / `:ets.update_counter` / hand to
  a reporter. Anything slower belongs behind a cast to your own process.
- A handler that raises is **detached permanently** by `:telemetry`. Silent loss
  of instrumentation is the failure mode — never write a handler that can crash
  on an unexpected metadata shape. Pattern match with a wildcard fallback clause.

```elixir
defmodule MyApp.Telemetry do
  def attach do
    :telemetry.attach_many(
      "my-app-cache-metrics",
      [
        [:my_app, :cache, :miss],
        [:my_app, :cache, :hit]
      ],
      &__MODULE__.handle_event/4,
      :no_config
    )
  end

  def handle_event([:my_app, :cache, outcome], %{count: count}, meta, _config) do
    # fast, non-blocking work only
  end

  def handle_event(_event, _measurements, _meta, _config), do: :ok
end
```

## Metrics

Use `telemetry_metrics` definitions plus a reporter; do not hand-roll counters.

- Put every metric definition in `MyApp.Telemetry.metrics/0` so there is one
  inventory of what the app reports.
- Choose the type deliberately: `counter` for occurrences, `sum` for totals,
  `summary` for latency distributions, `last_value` for gauges.
- Always set `unit: {:native, :millisecond}` on duration metrics — raw native
  units are meaningless in a dashboard.
- Use `tags:` sparingly and only over bounded-cardinality metadata. Use
  `tag_values:` to normalize (bucket a status code, strip ids from a path)
  before it becomes a tag.
- `telemetry_poller` is for periodic measurements of *state* (queue depth, ETS
  size, VM memory) — things nobody emits an event for. Register measurements as
  named function captures, same rule as handlers.

## OpenTelemetry

### Spans

- One span per meaningful unit of work. A span per function is noise; a span per
  external call, per job, per request is signal.
- Span names must be **low cardinality** — `"GET /users/:id"`, not
  `"GET /users/42"`. Variable parts are attributes.
- Attributes use the OTel semantic conventions where one exists
  (`http.request.method`, `db.system`, `messaging.destination.name`,
  `server.address`). Invent names only for domain-specific facts, and namespace
  them under your app: `my_app.tenant_id`.
- Record failures properly — an exception attribute is not enough:

```elixir
require OpenTelemetry.Tracer, as: Tracer

Tracer.with_span "sync_account" do
  Tracer.set_attributes(%{"my_app.account_id" => account.id})

  case Sync.run(account) do
    {:ok, result} ->
      Tracer.set_attribute("my_app.synced_count", result.count)
      {:ok, result}

    {:error, reason} = error ->
      Tracer.set_status(:error, inspect(reason))
      error
  end
end
```

`Tracer.with_span/3` ends the span even on a raise; `Tracer.start_span/2`
requires you to `end_span` yourself and is only for spans that outlive the
current lexical block.

### Context propagation across processes — the BEAM trap

The current span lives in the **process dictionary**. Any process you spawn
starts with an empty context, so its spans become orphaned roots instead of
children.

**Do not hand-roll this for tasks.** `opentelemetry_process_propagator` ships
drop-in `Task` wrappers that carry the caller's context across the boundary:

```elixir
alias OpentelemetryProcessPropagator.Task, as: Task

Task.async(fn -> do_work() end)
Task.async_stream(accounts, &sync/1, max_concurrency: 4)
```

It mirrors the `Task` API (`async/1`, `async/3`, `async_stream/3` and `/5`,
`start/1`, `start_link/1`, plus passthrough `await`, `yield`, `shutdown`) and
adds `*_with_span` / `*_with_linked_span` variants that open a child or linked
span in the spawned process. It wraps `Task` rather than redefining it, so it
changes nothing globally — the alias above is what makes it apply.

For a process that was already spawned without a context — a `GenServer`
started from a traced request, anything under `proc_lib` — recover the parent's
context from the process dictionary:

```elixir
case OpentelemetryProcessPropagator.fetch_parent_ctx(1, :"$callers") do
  :undefined -> :ok
  ctx -> OpenTelemetry.Ctx.attach(ctx)
end
```

Pass the key deliberately: `fetch_parent_ctx/0` defaults to `:"$ancestors"`,
which `proc_lib` sets — Elixir's `Task` uses `:"$callers"`, so the zero-arity
version silently misses task parents and returns `:undefined`.

Manual capture stays the fallback for boundaries no wrapper covers —
`GenServer.cast`, PubSub broadcasts, anything queued for later. Carry the
context in the message payload:

```elixir
GenServer.cast(pid, {:refresh, account_id, OpenTelemetry.Ctx.get_current()})

# in the callee
def handle_cast({:refresh, account_id, ctx}, state) do
  OpenTelemetry.Ctx.attach(ctx)
  ...
```

For work that crosses a service or a durable queue, propagate the **W3C
traceparent headers** instead of the raw context
(`:otel_propagator_text_map.inject/1` on the way out, `.extract/1` on the way
in); `opentelemetry_oban` does this for Oban jobs.

Do not attach a context that has already been closed out — a span whose parent
finished long ago produces a misleading trace. This is the real risk with
`cast` and queued messages, where the caller may return before the callee runs.

### Sampling and cost

- Traces are billed and stored per span. Do not span inside loops or per-row
  Ecto callbacks.
- Configure sampling at the SDK, not by conditionally skipping instrumentation
  in application code — conditional instrumentation makes traces structurally
  inconsistent and unreadable.
- Keep the parent-based sampler default so a sampled request stays sampled all
  the way down.

## Testing

`references/testing.md` covers asserting on `:telemetry` events —
`:telemetry_test.attach_event_handlers/2` and the named-function rule. For OTel,
assert on the emitted spans with the in-memory exporter rather than asserting on
`Tracer` calls; never assert on wall-clock durations.
