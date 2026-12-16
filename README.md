![Triage the risk, plan if needed, implement and review automatically. Review manually with another model family, verify fixes, push, open a PR, check CI, merge by hand and run retro.](assets/pipeline.png)

# Agent skills

Take a ticket from triage to merge with two code reviews. The agent runs the first. You start the second in a fresh session with a different model family.

## Get started

Install all 17 skills globally.

```sh
npx skills add IliasAlmerekov/agent-skills -g
```

Open your project and run `/agent-setup` once. It records your issue tracker, labels, domain docs and verification commands in `docs/agents/`. The `agent-` prefix lets you keep the original skills installed.

## Work through a ticket

1. **Triage.** Run `/agent-triage #42`. It checks the code and identifies [risk and required checks](skills/engineering/agent-triage/risk.md). Split large tickets with `/agent-to-tickets`.
2. **Plan if needed.** If the ticket is ready, skip to implementation. Otherwise choose a planning skill.
   - `/agent-grill-with-docs` asks you to settle requirements and design when there’s little relevant code.
   - `/agent-lplan` reads existing code and proposes a plan for approval when the project already has a pattern to follow.

   In Claude Code, both show short colored rounds and let you pick answers from a list. After you approve the plan, `/agent-to-spec` writes it to the ticket as the agent brief that `/agent-implement` reads. For Low and Medium risk it adds an execution plan, so you can plan on a strong model and run `/agent-implement` on a cheaper one.
3. **Implement.** Run `/agent-implement #42`. It tests each acceptance criterion, simplifies the diff, runs the first review and fixes confirmed bugs.
4. **Review independently.** Paste the `/agent-code-review second-pass` handoff into a fresh session. If GPT wrote the code, use Claude or Gemini. Share only the handoff so the reviewer forms an independent opinion.
5. **Fix and publish.** Return findings to the original session. Verify fixes with the independent reviewer. Use `/agent-pr` for the PR description and explicitly request the push and PR.
6. **Check CI.** `/agent-ci` follows the latest commit and limits automatic repairs to two rounds. Each code fix goes through both reviews. You complete the manual checks and merge.
7. **Learn from the PR.** Run `/agent-retro` after merge. It saves local metrics under Git’s common directory in `agent-retro/` and suggests checks for recurring bugs.

## What code review checks

Both reviews check project standards and ticket requirements. The diff determines which bug hunters check logic, state, data, security, compatibility and regressions. A separate verifier needs a code trace or reproduction to confirm a bug.

## Dependency map

| Skill | Calls or recommends | Reads |
| --- | --- | --- |
| `agent-triage` | `agent-grill-with-docs` or `agent-lplan` for planning, `agent-to-tickets` for large tickets | Issue tracker, triage labels, domain docs, brief templates |
| `agent-grill-with-docs` | `agent-grilling`, `agent-domain-modeling`, `agent-to-spec` | Triage notes and agent brief |
| `agent-lplan` | `agent-domain-modeling`, `agent-to-spec` | Triage notes and relevant code |
| `agent-to-spec` | None | Settled decisions, brief template and risk levels in `agent-triage` |
| `agent-implement` | `agent-tdd`, `agent-code-review` | Agent brief, issue tracker, and verification settings |
| `agent-tdd` | `agent-codebase-design` when the test interface is open | Agent brief |
| `agent-code-review` | Bug hunters and independent verifiers | Diff, spec, and coding standards |
| `agent-pr` | `agent-ci` after publication | Review evidence, verification settings and PR template |
| `agent-ci` | `agent-code-review` and manual review for fixes | PR head, checks and job logs |
| `agent-retro` | `agent-writing-for-agents` | Session history, both reviews, CI and PR comments |

## Sources

This workflow combines adaptations of [Matt Pocock's skills](UPSTREAM.md), [Lucas Meijer's lplan and simplify prompt](https://github.com/lucasmeijer/lucas-skills), and [Dietrich Gebert's Ponytail principle](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md). Ponytail guides planning, implementation and review toward the smallest change that meets the requirements.

## Uninstall

Run `/agent-uninstall` in your agent, or remove the global bundle from your terminal.

```sh
npx skills remove -g \
  agent-ci agent-code-review agent-codebase-design agent-domain-modeling \
  agent-grill-with-docs agent-grilling agent-implement \
  agent-lplan agent-pr agent-retro \
  agent-setup agent-tdd agent-to-spec agent-to-tickets \
  agent-triage agent-uninstall agent-writing-for-agents
```

The command removes the listed `agent-` skills. Older names such as `grill-with-docs` and your project settings stay in place.

[PR credits](skills/engineering/agent-pr/CREDITS.md) · [MIT license](LICENSE)
