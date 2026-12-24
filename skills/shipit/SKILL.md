---
name: shipit
description: |
  Prepare a branch for a pull request, then open the pull request. This skill runs the
  quality steps (format, compile, test, parallel reviewers, simplifier). Then it applies
  the evidence rules. Each pull request must show that the change operates correctly:
  before-and-after screenshots for a frontend change, an iex transcript for a backend
  change, and a safe-migration review for a migration. A repository can add its own rules
  in a local `ship-*` skill. Use this skill when the user says "open a PR", "ship this",
  "this branch is ready", "PR this up", "/shipit", or is about to run `gh pr create`.
compatibility: gh CLI, a repository with mix.exs (the Elixir steps are optional elsewhere)
metadata:
  author: dbern
  version: "2.1"
---

# Ship a branch

This skill has two gates. Do them in this sequence.

1. The quality gate (steps 1 to 4). The code must be correct.
2. The evidence gate (step 5). Proof that the code operates must be available.

Do not run `gh pr create` before step 6. If the user asks you to go directly to the pull
request, do step 5 first. The evidence gate is the primary function of this skill.

Two kinds of text must use ASD-STE100 Simplified Technical English: the pull request
(title and body), and any comment that stays in the code. Use short sentences, the active
voice, and one instruction in each sentence. Do not use idioms or metaphors. This rule does
not apply to your messages to the user. Write those normally.

## The local rules of the repository

This skill gives the general rules for an Elixir repository. A repository can have more
rules in a local skill with a name that starts with `ship-`.

Look in `.claude/skills` and `.agents/skills` for such a skill. If you find one, read it
before step 1. It can add a class, an evidence type, a title scope, or a step. The local
rules are additional. They do not remove a rule in this skill.

---

## 1. Find and classify the changes

```bash
BASE=$(git merge-base HEAD main)
git diff --name-only $BASE..HEAD
git log $BASE..HEAD --oneline
```

Classify the changed paths. The classes control which reviewers you start in step 3, and
which evidence you must collect in step 5. A branch can have more than one class. Then it
must have the evidence for each of its classes.

| Class | Paths |
|-------|-------|
| Frontend | `.heex`, `.js`, `.ts`, `.css`, `.scss`, LiveViews, components |
| Backend | `.ex` and `.exs` files with no user interface: contexts, GenServers, parsers, clients |
| Migration | `priv/repo/migrations/**` |
| Configuration | `config/**`, Dockerfiles, workflows, environment variables, feature flags |
| Test or document | only `test/**` or `*.md` files |

The local skill of the repository can add a class. An example is a class for code that
controls external hardware.

## 2. Run the checks

First, read `mix.exs` to find the aliases and the dependencies of the project. Then run
these commands in sequence.

- `mix format`
- `mix compile --warnings-as-errors`

Then run these commands at the same time. Do not run two `mix test` commands at the same
time in one worktree.

- `mix test`, or the test alias of the project
- `mix credo`, but only if `:credo` is a dependency

If a command fails, stop. Show the failures to the user. Do not start the reviews and do
not open the pull request until all the commands are successful.

## 3. Start the reviews in parallel

Start all the applicable reviewers in one message. Then they operate at the same time.
Give each reviewer the list of changed files and the output of `git diff $BASE..HEAD`.
Tell each reviewer to examine only those files.

- **Opus code review**. Always start this reviewer. Use an Agent with `model: opus`. Tell it
  to use the `code-review` skill on the difference of the branch.
- **elixir-reviewer**. Start it if a `.ex` or `.exs` file changed. It examines the code
  against the OTP and BEAM principles.
- **elixir-database-architect** and **ecto-index-optimizer**. Start them if the branch
  contains a migration or an Ecto query. An Ecto query includes a Repo call, a `from`
  query, or a change to a schema. Put their results into the summary of the
  elixir-reviewer. Then all the database results are in one place.
- **Frontend design expert**. Start it if a frontend file changed. Give it the
  `frontend-design` skill. Tell it to examine the LiveView and HEEx structure, the
  accessibility, the semantic HTML, the style consistency, and the HEEx errors. HEEx errors
  include logic in a template and too many assigns.

Wait until all the reviewers are complete. Then show one combined report to the user.

## 4. Simplify

Start the **code-simplifier:code-simplifier** agent. Give it the combined results from
step 3 and the list of changed files. Tell it to correct the specified problems from the
reviewers. General cleanup is not sufficient.

The code must explain itself. Tell the simplifier to obey these comment rules.

- Delete each comment that tells what the code does.
- Delete each comment that tells about a bug, a fix, or the history of a change.
- Keep a comment only if it gives necessary data that the code cannot give. An example is
  an external constraint or a reference to a specification.
- Use a maximum of one line for such a comment. Usually the correct quantity is zero.
- If a comment is necessary to make the code clear, make the code clear instead. Use a
  better name, or divide the function.
- Write a comment that stays in the code in ASD-STE100. One sentence, active voice.

Then run `mix format` and `mix compile --warnings-as-errors` again.

---

## 5. Collect the evidence

A pull request is a statement that the code operates correctly. The evidence lets the
reviewer agree with the statement. The reviewer must not have to build your configuration.

Each branch must have this evidence:

1. A record of a run from end to end. A successful test is not sufficient. You must operate
   the feature through its usual entry point.
2. The evidence in the pull request, in a form that the reviewer can do again.

Each class must have this additional evidence:

| Class | Necessary evidence |
|-------|--------------------|
| Frontend | A screenshot before the change and a screenshot after the change. Use the same route, the same window size, and the same theme. A screenshot of only the new condition is not evidence. The reviewer cannot see the change. |
| Backend | A short iex transcript. For a new feature, show the smallest call that operates. For a bug, show the same call before the fix and after the fix. Use real input. Show the real result. Remove the unwanted lines. |
| Migration | A review against `~/safe-ecto-migrations/README.md`. Give the locks that the migration takes. Tell if the migration is safe on a table that is in use. Give the backfill procedure and the rollback procedure. |
| Configuration | One line that tells how the value is set in production. Give the default value when the value is not set. |
| Test or document | The test run. No additional evidence is necessary. |

The local skill of the repository can add a row to this table. Apply those rows also.

If the table does not include the change, use your judgement. Tell the user which evidence
will show that the change operates. Then collect that evidence.

### How to collect the evidence

You can collect much of the evidence. Tell the user that you can do this.

- **Frontend**. Use the Tidewave `browser_eval` tool. It operates JavaScript in a real
  browser and controls the application. Use its `help` action first to get the list of the
  available actions. Get the screenshot of the initial condition before you change the
  branch, or get it from the base branch. If Tidewave is not available, use the
  chrome-devtools tools.
- **Backend**. Use the Tidewave `project_eval` tool to get the iex transcript.

### When the evidence is not available

Stop. Tell the user which evidence is absent. For each absent item, give the next step that
will supply it. An example is the iex call to run, or the route to record. Do not open the pull request. Do not open a draft pull request that lists the absent
items in the body.

You can collect the evidence, but you cannot decide that the evidence is not necessary.

### When a build or an external system is necessary first

Some evidence needs a build or a deployment that you cannot do locally. The local skill of
the repository gives that procedure. Read it. If that procedure needs a pull request first,
ask the user before you open it. Tell the user why the pull request must open without
evidence. Then collect the evidence and put it in the body.

---

## 6. Write the pull request

Write the title in the conventional commit format: `type(scope): description`. The scope is
the application or the area that changed. Use a scope from the recent commits of the
repository, or a scope from the local skill.

The body has two sections and no other sections.

```markdown
## Summary
- 5 to 10 short bullets. Give the change and the code path.
- A "Deferred:" line, if you did not do part of the work.
- The issue link, if a ticket is available.

## Evidence
<the screenshots, or the iex transcript, or the record of the device run>
```

Obey these rules for the body.

- Write the title and the body in ASD-STE100. Use short sentences and the active voice.
- Do not write a `## Test plan` section. Do not write a list of verification steps. The
  evidence is not a test plan. The evidence shows what occurred. A test plan tells the
  reviewer what to do.
- Put the screenshots in a table with two columns: before and after.
- Put an iex transcript in a `<details><summary>iex</summary>` block.
- Write the migration note and the configuration note as one line each, in the Evidence
  section.
- Do not write an explanation of the reason for the change. Do not write the review
  results. Do not include a link to a session. Do not add a co-author line. Put such data
  in the conversation or in the commit message.

## 7. Open the pull request

Push the branch first. Use `--no-verify` if a hook is slow or not applicable.

```bash
git push -u origin $(git branch --show-current)
```

Then open the pull request.

```bash
gh pr create --draft --title "type(scope): description" --body-file <path>
```

Always use `--draft`. Use a different value only if the user says that the pull request is
ready for review.

After the pull request opens, do these steps.

- Apply the build labels, if a device test is not complete.
- Put the evidence in the body, not in a comment, when the evidence becomes available.

## 8. Do the local steps

Do the additional steps from the local skill of the repository. An example is a link to an
issue tracker. If the repository has no local skill, the work is complete.
