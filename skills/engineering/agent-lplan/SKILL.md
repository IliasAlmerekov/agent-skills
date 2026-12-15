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

- Number proposals `1`, `2`, `3`. Each has a short title, a statement of one or two sentences in the glossary's ubiquitous language, its trade-offs, and one to three alternatives lettered `A`, `B`, `C`.
- Order proposals by how much of the plan would change if the maintainer pushed back, most first.
- Write up to 4 per round, so one dialog holds the round. Leave later-stage choices for later rounds.
- The plan covers everything the brief needs: the acceptance criteria `AC1`, `AC2`, ..., the seams under test with what each catches, and the design decisions.
- A proposal stays open until the maintainer accepts it; then it is a **decision**.

The maintainer replies tersely; read their intent. When they push back on a proposal, reopen every later proposal that the change affects, even one they accepted in the same dialog.

Open every reply after feedback with one line: how you read the decision, and the tally of proposals still open. Then the next round, carrying every open proposal forward.

### Format

The maintainer scans a round in the terminal, where plain prose is one colour and tires them. Colour comes from Markdown: a `diff` block renders `+` lines green and `-` lines red, and inline code gets an accent. Print each proposal in this shape, with a rule (`---`) between proposals:

````markdown
### 1. <Title>

<Statement, with `identifiers`, `paths` and `AC1` ids in inline code.>

```diff
+ <what it gains, 10 words at most>
- <what it costs, 10 words at most>
```
````

Give each proposal one to three trade-off lines. Alternatives appear only in the dialog.

### Dialog

End the round by calling `AskUserQuestion` with one question per proposal:

- `header`: the number and a keyword, 12 characters at most, like `1 Storage`.
- `question`: the proposal restated in one sentence, so it reads without the text above.
- `options`: first `Accept (Recommended)`, with the main reason as its description. Then one option per alternative, labelled `A: <name>`, with the cost that ruled it out as its description.

The dialog adds a free-text answer by itself. Read text there as pushback or a question about that proposal.

### Typed replies

Without `AskUserQuestion`, list each proposal's lettered alternatives under its `diff` block, and end the first round with this table. Read the same replies whenever the maintainer types them instead of choosing:

| Reply | Meaning |
| --- | --- |
| `accept` | Accepts all proposals. |
| `accept, but I don't know about 3..` | Accepts only 1 and 2. Assumes they have not read 4. |
| `3b` | Accepts 1 and 2, rejects 3, and chooses alternative 3b instead. Assumes they have not read 4. |
| `implement` | Accepts all proposals, writes the spec, and hands off to `/agent-implement`. |

## 3. Assumption sweep

Rounds end when every proposal is a decision. Then list every choice the plan relies on that no proposal stated: defaults you picked, behaviour you inferred from code, edge cases you settled in passing. Each one becomes a proposal in the final rounds.

Done when those rounds are accepted and every "What we still need" question, acceptance criterion and seam is a decision.

## 4. Write the spec

When the sweep is done, ask in a last dialog whether to write the spec and hand off to `/agent-implement`, or keep refining. The first choice means `implement`.

After `implement`, list the sweep's assumptions in your reply as accepted and call the Skill tool with "agent-to-spec". The readiness mark is `(lplan)`. Then tell the maintainer to run `/agent-implement` on the issue.
