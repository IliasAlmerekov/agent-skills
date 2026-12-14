![Agent triage branches to agent-grill-with-docs or agent-lplan, then rejoins at agent-implement. A new agent reviews the work before fixes, push and PR, and agent-retro.](assets/pipeline.png)

# Agent skills

A hybrid workflow for coding agents. It combines forks of [Matt Pocock's skills](UPSTREAM.md), [Lucas Meijer's lplan and simplify prompt](https://github.com/lucasmeijer/lucas-skills), and [Dietrich Gebert's Ponytail principle](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md). The planning, implementation, and review skills use it to keep each change as small as the task allows.

## How it works

1. **Triage.** Run `/agent-triage #42`. It checks the ticket against the code and writes a brief for ready work.
2. **Plan if needed.** Use `/agent-grill-with-docs` for a new feature with little or no relevant code. The agent asks you to settle the requirements and design. Use `/agent-lplan` when enough relevant code exists for the agent to read it, propose a plan, and ask you to approve it. A ready ticket goes straight to implementation.
3. **Implement.** Run `/agent-implement #42`. It builds the change with tests, simplifies the diff, and runs its first code review.
4. **Review again.** Always run `/agent-code-review` in a fresh session with a new agent. Give it the handoff so it can check the diff independently.
5. **Fix and ship.** Send confirmed findings back to the implementation session. Verify the fixes, use `/agent-pr` to write the PR body, then push and open the pull request.
6. **Retro.** After merge, run `/agent-retro` to turn review feedback into improvements to tests, rules, or skills.

## What code review checks

`agent-code-review` checks the diff against the coding standards and the ticket. Bug hunters look for logic errors. A separate verifier challenges each candidate and confirms it only with a code trace or a reproduction.

## Dependency map

Run `/agent-setup` once per repo. It writes the issue tracker, triage labels, domain docs, and verification settings under `docs/agents/`.

| Skill | Calls or recommends | Reads |
| --- | --- | --- |
| `agent-triage` | `agent-grill-with-docs` or `agent-lplan` for planning, `agent-to-tickets` for large tickets | Issue tracker, triage labels, domain docs, brief templates |
| `agent-grill-with-docs` | `agent-grilling`, `agent-domain-modeling` | Triage notes and agent brief |
| `agent-lplan` | `agent-domain-modeling` | Triage notes, relevant code, and the brief update rules in `agent-grill-with-docs` |
| `agent-implement` | `agent-tdd`, `agent-code-review` | Agent brief, issue tracker, and verification settings |
| `agent-tdd` | `agent-codebase-design` when the test interface is open | Agent brief |
| `agent-code-review` | Bug hunters and independent verifiers | Diff, spec, and coding standards |
| `agent-pr` | | Verification settings and repo PR template |
| `agent-retro` | `agent-writing-for-agents` | Session history and PR review comments |

## Install

Install the full bundle, then run `/agent-setup` in your project. The `agent-` names allow the original skills to stay installed alongside this bundle.

```sh
npx skills add IliasAlmerekov/agent-skills -g
```

## Uninstall

Run `/agent-uninstall` in your agent, or remove the global bundle from your terminal.

```sh
npx skills remove -g \
  agent-code-review agent-codebase-design agent-domain-modeling \
  agent-grill-with-docs agent-grilling agent-implement \
  agent-lplan agent-pr agent-retro \
  agent-setup agent-tdd agent-to-tickets \
  agent-triage agent-uninstall agent-writing-for-agents
```

The command removes the listed `agent-` skills. Older names such as `grill-with-docs` and your project settings stay in place.

[PR credits](skills/engineering/agent-pr/CREDITS.md) · [MIT license](LICENSE)
