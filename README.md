# agent-skills

Skills for AI coding agents. Most are forked from Matt Pocock's
[mattpocock/skills](https://github.com/mattpocock/skills); `skills/frontend/`
and `skills/engineering/lplan` hold skills of this repo's own. They work with any
agent that loads `SKILL.md` files, including Claude Code, Codex, Cursor, Cline
and Amp. Some steps name Claude Code tools such as `AskUserQuestion`,
`SendMessage` and worktree isolation for subagents. Other agents use their own
equivalent, or skip the step when they have none.

The other eight skills in `skills/engineering/` are modified versions of the upstream skills with the
same names. They keep the upstream names so they replace the originals when
installed. Skills not listed here are unchanged and still come from upstream.
[UPSTREAM.md](UPSTREAM.md) records the commit each skill was forked from.

## Own skills

- `lplan` plans an issue through numbered proposals instead of questions. It
  reads the code first, then writes the answer it would ask about as a
  proposal with a rationale and lettered alternatives, most plan-changing
  first. The maintainer replies tersely (`accept`, `3b`, `implement`). A final
  round turns every silent assumption into a proposal. Like `grill-with-docs`
  it starts from the triage notes, records terms and decisions with
  `domain-modeling`, and updates the agent brief. The rationale and
  alternatives sit in a local HTML page with collapsed sections, linked from
  each proposal. Based on the idea of Lucas Meijer's
  [lplan](https://github.com/lucasmeijer/lucas-skills/blob/main/skills/lplan/SKILL.md).
- `react-view-layer` keeps React components a passive view: a view model hook
  owns state and requests, feature code renders project wrappers instead of raw
  tags or UI-kit components, layout components own the page grid, and `Show`,
  `LoaderGate` and slots replace nested ternaries, visibility props and prop
  drilling. It ships an ESLint config for the mechanical rules, a block for the
  project's `CODING_STANDARDS.md`, and starting implementations of `Show` and
  `LoaderGate`.

## What changed in the forked skills

- `implement` dispatches the work to an executor subagent instead of writing
  the code itself. It writes the executor a dispatch brief, checks the executor's report
  against the branch, has the executor simplify its own diff, runs
  `code-review` with fresh agents, and sends the fixes back. It reruns lint and the full verification itself instead of trusting the
  executor's report. A small change (one file, about 30 lines) skips the executor, and the
  executor stops to ask when a choice changes user-facing behavior, a public
  API or stored data. Each acceptance criterion needs a proof: a runtime run of the user
  scenario, a property-based test, or a differential test against the old code.
  Before every commit the executor runs the repo's autofix and lint commands,
  and it asks before it adds a lint suppression or a baseline entry.
  The final report ends with a handoff block for a second review in a new session.
- `code-review` adds a third axis, Bugs. Hunter subagents propose bugs and one
  verifier per hypothesis tries to refute it. A hard baseline of rule
  violations applies unless a repo turns an item off in `CODING_STANDARDS.md`.
- `triage` opens each ticket with a short plain-language summary of what it is
  about and what the work requires. It adds a `debt` category and numbered
  acceptance criteria (`AC1`, `AC2`). Before any brief it assesses the issue:
  too large for one PR goes to `/to-tickets`, open design questions go to
  `needs-grill`, missing reporter facts go to `needs-info`. For `needs-grill`
  it offers `/lplan` or `/grill-with-docs` and recommends one: `lplan` when
  the code answers most open questions, `grill-with-docs` when only the
  maintainer can. The agent brief
  gains `Seams under test`, `Decisions` and `Readiness` fields.
- `grill-with-docs` starts from the open questions in the triage notes.
  It writes each question in ASD-STE100 Simplified Technical
  English and updates the issue's agent brief once the decisions are settled.
- `tdd` treats the brief's test criteria as agreed seams and ends with a
  plain-language report: problem, solution, example, files, touched tests.
- `pr` uses the repo's own PR template when it has one, adds a Mermaid state
  diagram for state model changes, and closes the evidence with a human check
  list.
- `retro` also reads the review comments on the session's pull request.
- `setup-matt-pocock-skills` writes a `docs/agents/verification.md` file that
  `implement` reads to find the autofix, lint and test commands and how to
  drive the app.

## Dependencies

These skills call upstream skills from
[mattpocock/skills](https://github.com/mattpocock/skills), so install those too:

- `grilling`: called by `grill-with-docs`.
- `domain-modeling`: called by `grill-with-docs` and `lplan`.
- `codebase-design`: called by `tdd`.
- `to-tickets`: suggested by `triage` for an issue too large for one PR.
- `writing-for-agents`: called by `retro`.

Some steps also name tools from the author's own setup that are not published
here. The skills still run without them; the step that names one is skipped.

- `garden` skill: the debt ticket format in `triage` and `retro`.
- `commit-gate` hook: `code-review` keeps verifier tests out of the main
  working tree so the hook does not block the next commit.
- `protect-tests` hook: blocks edits to existing tests, as `tdd` describes.

## Install

```sh
npx skills add IliasAlmerekov/agent-skills -g
```

## License

MIT. The original skills are copyright Matt Pocock, the changes are copyright
Ilias Almerekov. See [LICENSE](LICENSE).
