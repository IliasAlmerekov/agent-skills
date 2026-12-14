# agent-skills

Skills for AI coding agents that take a ticket from triage to a merged pull
request. This is a hybrid. Most skills are forks of Matt Pocock's skills,
changed and joined into one pipeline, with ideas from a few other authors.

The skills work with any agent that loads `SKILL.md` files, including Claude
Code, Codex, Cursor, Cline and Amp. Some steps name Claude Code tools such as
`AskUserQuestion`, `SendMessage` and worktree isolation for subagents. Other
agents use their own equivalent, or skip the step when they have none.

## Where the skills come from

- [Matt Pocock's skills](https://github.com/mattpocock/skills) are the base.
  Eight skills here are modified forks. They keep the upstream names, so they
  replace the originals when installed. [UPSTREAM.md](UPSTREAM.md) records the
  commit each one was forked from.
- `lplan` is based on Lucas Meijer's
  [lplan](https://github.com/lucasmeijer/lucas-skills/blob/main/skills/lplan/SKILL.md).
  The simplify pass in `implement` is based on his
  [simplify prompt](https://github.com/lucasmeijer/lucas-skills/blob/main/prompts/simplify.md).
  Both are rewritten for this pipeline.
- [ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert
  gives the rule of the smallest complete change. It is not part of this repo.
  The author keeps its rules in each project's `AGENTS.md`, and the simplify
  pass and the review's Speculative Generality check apply the same rule to
  the diff.
- The menu of visuals in `pr` comes from Dex Horthy's `show-me` skill. See
  [pr/CREDITS.md](skills/engineering/pr/CREDITS.md).

## The pipeline

Run `/setup-matt-pocock-skills` once per repo first. It writes the
`docs/agents/` files that the other skills read: the issue tracker, the triage
labels, the domain docs and the verification commands.

```mermaid
flowchart TD
    T["/triage #42"] --> A{"What does the ticket need?"}
    A -- "too large for one PR" --> TT["/to-tickets"]
    TT --> T
    A -- "facts from the reporter" --> INFO["needs-info"]
    INFO --> T
    A -- "nothing, it is ready" --> IMP
    A -- "design decisions" --> Q{"Does the project's code<br/>answer most open questions?"}
    Q -- "no, a new feature with little code" --> G["/grill-with-docs<br/>the agent asks, you answer"]
    Q -- "yes, a change or a feature in existing code" --> L["/lplan<br/>the agent proposes, you accept"]
    G --> IMP["/implement #42<br/>executor, simplify, code review, fixes"]
    L --> IMP
    IMP --> R2["second /code-review<br/>new session, fresh agent"]
    R2 --> FIX["fix the findings"]
    FIX --> PR["/pr, push, merge"]
    PR --> RETRO["/retro"]
    RETRO -. "debt tickets and skill fixes" .-> T
```

1. **Triage.** `/triage #42` reads the ticket, checks it against the code and
   sorts it. A ready ticket gets an agent brief with numbered acceptance
   criteria. A ticket with open design questions gets triage notes that list
   them, and a recommendation: `/lplan` or `/grill-with-docs`.
2. **Plan.** `/grill-with-docs` or `/lplan` settles the open questions, records
   new terms and decisions in `GLOSSARY.md` and ADRs, and updates the agent
   brief with acceptance criteria, seams under test and decisions.
3. **Implement.** `/implement #42` writes a dispatch brief and hands it to an
   executor subagent, which works test-first with `tdd`. When the executor
   reports, `implement` checks the report against the branch, has the executor
   simplify its own diff, runs `code-review` with fresh agents and sends the
   findings back to the executor to fix. Each acceptance criterion needs a
   proof: a run of the user scenario, a property-based test, or a differential
   test against the old code.
4. **Second review.** `implement` ends with a handoff block. Paste it into a
   new session and run `/code-review` there, on a model from another family if
   you can. The second reviewer has never seen the first run, so it does not
   share that run's blind spots. Do not skip this step.
5. **Fix.** Send the confirmed findings back to the `implement` session.
6. **Pull request.** `/pr` writes the PR body, citing the acceptance criteria
   and listing the bugs that review caught. Push and merge.
7. **Retro.** After the merge, `/retro` reads the PR's review comments as
   mistakes that got past every earlier step. It proposes a lint rule, a
   coding standard or a skill change for each one, and files debt tickets
   that go back to triage.

## lplan or grill-with-docs

Both skills start from the triage notes and end with the same updated brief.
They differ in who supplies the answers.

|              | `lplan`                                                    | `grill-with-docs`                                       |
| ------------ | ---------------------------------------------------------- | ------------------------------------------------------- |
| Use it for   | a change, or a new feature inside code that already exists | a new feature with little or no code in the project yet |
| Who answers  | the code, which the agent reads before proposing           | you, when the agent asks                                |
| One round    | 4 to 10 numbered proposals, the most plan-changing first   | every question whose prerequisites are already settled  |
| Your reply   | `accept`, `3b`, `accept, but I don't know about 4..`       | an answer to each question                              |
| Ends when    | every proposal is accepted, including the assumption sweep | no open question is left in the design tree             |

Pick by where the answers live. In existing code most open questions are
about how: where the change goes, which module owns it, which pattern to copy.
The agent can read those answers, so it is faster to write them as proposals
and let you correct the wrong ones. A new feature raises questions about what:
the requirements, the scope, the words for new domain concepts. Only you know
those, so the agent asks.

A proposal is easy to accept without reading it closely. To make up for
that, `lplan` ends with an assumption sweep. Every default the agent picked
and every behavior it inferred from the code becomes one more proposal for
you to accept or reject.

## Code review and the bug hunters

`code-review` reviews `git diff <base>...HEAD` along three axes. Each axis
runs in its own subagent with a fresh context, in parallel:

- **Standards.** The repo's documented standards, plus a hard baseline of rule
  violations and a baseline of code smells such as Speculative Generality.
- **Spec.** Whether the diff does what the ticket asked.
- **Bugs.** Logic errors, found by hunters and checked by verifiers.

The Bugs axis runs in two stages. First, up to four hunters read the diff,
each looking for one kind of bug:

- logic and edge cases: off-by-one, null paths, empty collections, wrong conditions;
- async and state: race conditions, stale closures, unawaited promises, swallowed errors;
- security and data: unvalidated input, injection, secrets, data leaking between users;
- cross-file consistency: callers of a changed function that were not updated.

A diff under 50 changed lines gets only the first hunter. Each hunter reports
at most 8 hypotheses, each with a `file:line`, the input that triggers the
failure, and the expected and actual result.

Then one verifier per hypothesis tries to refute it. A verifier returns
CONFIRMED only with evidence: a trace through the real code with `file:line`
at each step, or a failing test that it writes in a separate worktree.
`code-review` drops the refuted hypotheses, so the report holds only bugs that
a verifier traced or reproduced. Each failing test becomes a proposed
regression test for the fix.

## The skills

- `triage` opens each ticket with a short plain-language summary. It adds a
  `debt` category and numbered acceptance criteria (`AC1`, `AC2`). Before any
  brief it assesses the ticket. A ticket too large for one PR goes to
  `/to-tickets`, open design questions go to planning, and missing reporter
  facts go to `needs-info`. The agent brief gains `Seams under test`,
  `Decisions` and `Readiness` fields.
- `lplan` plans through numbered proposals, each with a rationale and
  lettered alternatives. The rationale and alternatives sit in a local HTML
  page with collapsed sections, linked from each proposal, so the chat shows
  only the proposals.
- `grill-with-docs` writes each question in ASD-STE100 Simplified Technical
  English and updates the agent brief once the decisions are settled.
- `implement` sends the work to an executor subagent. It reruns lint and the
  full verification itself instead of trusting the executor's report. A small
  change (one file, about 30 lines) skips the executor. The executor stops to
  ask when a choice changes user-facing behavior, a public API or stored data,
  and before it adds a lint suppression. Before every commit it runs the
  repo's autofix and lint commands.
- `tdd` treats the brief's acceptance criteria and seams as agreed, and ends
  with a plain-language report: problem, solution, example, files, touched
  tests.
- `code-review` adds the Bugs axis described above.
- `pr` uses the repo's PR template when it has one, adds a Mermaid state
  diagram for state model changes, and ends with a checklist of manual checks.
- `retro` also reads the review comments on the session's pull request.
- `setup-matt-pocock-skills` writes the `docs/agents/` files. It creates the
  category and state labels for triage, finds the command prefix (`ddev exec`,
  `docker compose exec app`) and the lint and test commands, and puts the
  `Agent skills` block in `AGENTS.md` with an import from `CLAUDE.md`, so
  Codex and Claude Code read the same config.

## Dependency map

Skills marked with * come from [mattpocock/skills](https://github.com/mattpocock/skills).
The `docs/agents/` files come from `setup-matt-pocock-skills`.

| Skill                      | Calls                                              | Reads                                                                        |
| -------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------- |
| `triage`                   | suggests `lplan`, `grill-with-docs`, `to-tickets`* | `docs/agents/`, its own `AGENT-BRIEF.md` and `OUT-OF-SCOPE.md`               |
| `lplan`                    | `domain-modeling`*                                 | the "Update the brief" section of `grill-with-docs`, `triage/AGENT-BRIEF.md` |
| `grill-with-docs`          | `grilling`*, `domain-modeling`*                    | `triage/AGENT-BRIEF.md`                                                      |
| `implement`                | `tdd`, `code-review`                               | `docs/agents/issue-tracker.md`, `docs/agents/verification.md`                |
| `tdd`                      | `codebase-design`*                                 | the agent brief                                                              |
| `code-review`              | none                                               | `docs/agents/issue-tracker.md`, the repo's `CODING_STANDARDS.md`             |
| `pr`                       | none                                               | `docs/agents/verification.md`                                                |
| `retro`                    | `writing-for-agents`*                              | the PR's review comments                                                     |
| `setup-matt-pocock-skills` | none                                               | the repo's config files                                                      |

For the whole pipeline, take all nine skills from this repo and the five
starred upstream skills. A single skill needs only its own row. For example,
`code-review` alone needs nothing but a configured `docs/agents/issue-tracker.md`.

Some steps name tools from the author's own setup that are not published
here. The skills run without them, and skip the step that names one.

- `garden` skill: files debt tickets in the format `triage` and `retro` expect.
- `commit-gate` hook: `code-review` keeps verifier tests out of the main
  working tree so the hook does not block the next commit.
- `protect-tests` hook: blocks edits to existing tests, as `tdd` describes.

## Install

With the [`skills`](https://skills.sh) installer, add the upstream skills
first and this repo second, so the forks here replace the upstream versions:

```sh
npx skills add mattpocock/skills -g -s grilling domain-modeling codebase-design writing-for-agents to-tickets
npx skills add IliasAlmerekov/agent-skills -g
```

Without `-s`, the installer lets you pick skills from a list. `-l` lists the
skills in a repo without installing anything. `npx skills update` pulls new
versions later.

To copy by hand instead, copy each skill's whole folder, not only its
`SKILL.md`, because several skills link to files next to them. Put the folders
in `~/.claude/skills/` for Claude Code, or in `~/.agents/skills/` for Codex and
other agents. Take the dependencies from the map above. A copied skill does
not update itself.

## License

MIT. The original skills are copyright Matt Pocock, the changes are copyright
Ilias Almerekov. See [LICENSE](LICENSE).
