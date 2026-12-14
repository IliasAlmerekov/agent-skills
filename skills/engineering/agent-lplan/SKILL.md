---
name: agent-lplan
description: Align on a plan through numbered proposals instead of questions, and write its docs and agent brief. The proposal-style alternative to grill-with-docs.
disable-model-invocation: true
---

Based on the idea of Lucas Meijer's [lplan](https://github.com/lucasmeijer/lucas-skills/blob/main/skills/lplan/SKILL.md), wired into the triage pipeline.

Call the Skill tool with "agent-domain-modeling": terms and decisions settled here land in `GLOSSARY.md` and ADRs as they settle.

## 1. Research

Read the issue, its thread and its triage notes. Their "What we still need" questions are the first proposals you write.

Then read code until it stops improving your proposals: the idiomatic approach in this repo, the modules the change touches, the challenges the build will hit. Every fact you can look up is yours to find; the maintainer only decides.

## 2. Rounds of proposals

You build alignment by writing the answer to each question you would ask, as a **proposal**.

Recommend the smallest design that meets the acceptance criteria. Point to existing code the plan can reuse. Include new abstractions, options, or dependencies only when a requirement needs them.

- Number proposals `1`, `2`, `3`. Each has a one-paragraph statement in the glossary's ubiquitous language, and a **background**: a title like "Why not redis?", the rationale, then "Alternatives:" lettered `A`, `B`, `C`.
- Order proposals by how much of the plan would change if the maintainer pushed back, most first.
- Aim for 4–10 per round. Leave later-stage choices for later rounds.
- The plan covers everything the brief needs: the acceptance criteria `AC1`, `AC2`, ..., the seams under test with what each catches, and the design decisions.
- A proposal stays open until the maintainer accepts it; then it is a **decision**.

The maintainer replies tersely; read their intent. When they push back on a proposal, assume they have not read past it: renumber and rewrite the proposals after it freely.

Open every reply after feedback with one line: how you read the decision, and the tally of proposals still open. Then the next round, carrying every open proposal forward.

The first round ends with this table, rendered as a Markdown table. Later rounds omit it.

| Reply | Meaning |
| --- | --- |
| `accept` | Accepts all proposals. |
| `accept, but I don't know about 4..` | Accepts only 1, 2 and 3. Assumes you have not read 5, 6 or 7. |
| `3b` | Accepts 1 and 2, rejects 3, and chooses alternative 3b instead. Assumes you have not read 4, 5 or 6. |
| `implement` | Accepts all proposals, writes the brief, and hands off to `/agent-implement`. |

### Fold-outs

The background stays one click away, so the round reads as proposals alone. Keep every HTML tag out of the reply text: the terminal shows it raw.

1. Copy `fallback-render.html` from this skill's folder to `/tmp/lplan/<issue-or-slug>/round-<N>.html` and fill it: one section per proposal, background collapsed.
2. In the reply, write each proposal's statement, followed by a link to its anchor, `file:///tmp/lplan/<slug>/round-<N>.html#p<N>`.

Under WSL the Windows browser opens the file through `file://wsl.localhost/<distro>/tmp/...`, where `<distro>` is `$WSL_DISTRO_NAME`. Link that form.

## 3. Assumption sweep

Rounds end when every proposal is a decision. Then list every choice the plan relies on that no proposal stated: defaults you picked, behaviour you inferred from code, edge cases you settled in passing. Each one becomes a proposal in a final round.

Done when that round is accepted and every "What we still need" question, acceptance criterion and seam is a decision.

## 4. Update the brief

Follow the "Update the brief" section of [grill-with-docs](../agent-grill-with-docs/SKILL.md), with one change: **Readiness** reads `ready-for-agent (lplan)`.

After `implement`, list the sweep's assumptions in your reply as accepted, update the brief, then tell the maintainer to run `/agent-implement` on the issue.
