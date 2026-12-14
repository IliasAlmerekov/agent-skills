![The pipeline starts with triage, branches to grill-with-docs or lplan, then rejoins at implement. A new agent reviews the work before fixes, push and PR, and retro.](assets/pipeline.png)

# Agent skills

A hybrid workflow for coding agents. It combines forks of [Matt Pocock's skills](UPSTREAM.md), [Lucas Meijer's lplan and simplify prompt](https://github.com/lucasmeijer/lucas-skills), and [Ponytail's approach](https://github.com/DietrichGebert/ponytail) of making the smallest complete change.

## How it works

1. **Triage.** Run `/triage #42`. It checks the ticket against the code and writes a brief for ready work.
2. **Plan if needed.** Use `/grill-with-docs` for a new feature with little or no relevant code. The agent asks you to settle the requirements and design. Use `/lplan` when enough relevant code exists for the agent to read it, propose a plan, and ask you to approve it. A ready ticket goes straight to implementation.
3. **Implement.** Run `/implement #42`. It builds the change with tests, simplifies the diff, and runs its first code review.
4. **Review again.** Always run `/code-review` in a fresh session with a new agent. Give it the handoff so it can check the diff independently.
5. **Fix and ship.** Send confirmed findings back to the implementation session. Verify the fixes, use `/pr` to write the PR body, then push and open the pull request.
6. **Retro.** After merge, run `/retro` to turn review feedback into improvements to tests, rules, or skills.

## What code review checks

`code-review` checks the diff against the coding standards and the ticket. Bug hunters look for logic errors. A separate verifier challenges each candidate and confirms it only with a code trace or a reproduction.

## Dependency map

Run `/setup-matt-pocock-skills` once per repo. It writes the issue tracker, triage labels, domain docs, and verification settings under `docs/agents/`.

| Skill | Calls or recommends | Reads |
| --- | --- | --- |
| `triage` | `grill-with-docs` or `lplan` for planning, `to-tickets` for large tickets | Issue tracker, triage labels, domain docs, brief templates |
| `grill-with-docs` | `grilling`, `domain-modeling` | Triage notes and agent brief |
| `lplan` | `domain-modeling` | Triage notes, relevant code, and the brief update rules in `grill-with-docs` |
| `implement` | `tdd`, `code-review` | Agent brief, issue tracker, and verification settings |
| `tdd` | `codebase-design` when the test interface is open | Agent brief |
| `code-review` | Bug hunters and independent verifiers | Diff, spec, and coding standards |
| `pr` | | Verification settings and repo PR template |
| `retro` | `writing-for-agents` | Session history and PR review comments |

## Install

Install the upstream dependencies first.

```sh
npx skills add mattpocock/skills -g -s grilling domain-modeling codebase-design writing-for-agents to-tickets
npx skills add IliasAlmerekov/agent-skills -g
```

[PR credits](skills/engineering/pr/CREDITS.md) · [MIT license](LICENSE)
