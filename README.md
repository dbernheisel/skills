# skills

Agent skills by [David Bernheisel](https://github.com/dbernheisel), packaged as a
Claude Code plugin marketplace.

## Install

```
/plugin marketplace add dbernheisel/skills
/plugin install dbern-skills@dbernheisel
```

## Skills

### `visualize-svg`

Creates and previews animated SVG explainers with playback controls, timeline
scrubbing, zoom and pan, WebM export, and GitHub PR attachment guidance. Adapted from
[veelenga/preview-skills](https://github.com/veelenga/preview-skills/tree/main/skills/preview-svg).

### `elixir-conventions`

Elixir, Ecto, Phoenix and ExUnit conventions. The guidance is split by layer so a
project only loads what it uses:

| Working on | Reads |
| --- | --- |
| Any Elixir | `references/elixir-conventions.md` |
| Ecto schemas, changesets, queries | `references/ecto-conventions.md` |
| Ecto migrations, data migrations, backfills | `+ references/migrations.md` |
| Routers, controllers, LiveViews, HEEx | `references/phoenix-conventions.md` |
| ExUnit tests | `references/testing.md` |

The migrations reference is derived from
[fly-apps/safe-ecto-migrations](https://github.com/fly-apps/safe-ecto-migrations)
(`README.md` and `Backfilling.md`).

### `domain-driven-feature-design`

A five-phase procedure for turning a feature request into a design: establish the
domain language, locate the bounded context, model the change, place the
behavior, then pressure-test it against a table of structural smells. Outputs a
design document, not a lecture. Language-agnostic, with a section on translating
the patterns into Elixir.

Includes a "when not to use this" section — CRUD screens, spikes, and generic
subdomains do not get a modeling session.

### `ship`

Prepares a branch for a pull request and opens it. Two gates: quality (format,
compile, test, credo, parallel reviews, simplification) and evidence — every pull
request must show a run from end to end, with before/after screenshots for a
frontend change, an iex transcript for a backend change, and a safe-migration
review for a migration. Missing evidence stops the pull request; it is not
written up as a gap in the body.

A repository can extend it with a local `ship-*` skill that adds its own classes,
evidence, title scopes and steps.

## Agents

| Agent | Does |
| --- | --- |
| `elixir-developer` | Writes Elixir with OTP/BEAM-first design |
| `elixir-reviewer` | Opinionated review against OTP and BEAM principles |
| `elixir-database-architect` | Ecto schema design, migration safety, PostgreSQL |
| `ecto-index-optimizer` | Finds missing and redundant indexes |
| `comms-reviewer` | Turns a branch into a PR description |


## Adding a skill, agent, or command

Drop a directory under `skills/` containing a `SKILL.md`, or a markdown file with
`name`/`description` frontmatter under `agents/` or `commands/`, then bump
`version` in `.claude-plugin/plugin.json` — installed copies are cached by version
and won't pick up changes without it.

## License

MIT
