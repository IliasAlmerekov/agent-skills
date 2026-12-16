---
name: agent-to-spec
description: Write the spec, an Agent Brief on the ticket, from decisions already settled in this conversation. Use when a planning session (agent-lplan, agent-grilling) ends with the user's go-ahead, or the user asks to turn the discussion into a spec.
---

The **spec** is the Agent Brief, and the ticket holds exactly one. Synthesize it from what this conversation settled. `agent-implement` and the reviewers start in a fresh session and see only the ticket, so whatever the spec leaves out is lost. The code is usually written by the **executor tier**, a cheaper model that fills a gap with a guess:

| Family | Executor tier |
| --- | --- |
| Claude | Sonnet 5.5 (`model: "sonnet"`) |
| GPT | `gpt-6.1-terra` |
| Gemini | Hydrogen |

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/agent-setup`.

## 1. Find the ticket

- **The session is about a ticket:** update its Agent Brief in place. With no brief on it yet, post one as a comment.
- **The session is about a spec file:** update the brief section of that file.
- **Neither:** create a ticket. Its body says in two or three sentences what the user needs and why; the brief goes in the first comment.

## 2. Write the brief

Use the format of the `agent-triage` skill's [AGENT-BRIEF.md](../agent-triage/AGENT-BRIEF.md), in the glossary's vocabulary, respecting the ADRs in the area. Explore the code where the conversation left a section without facts.

- **Risk**: the [level, failure and checks](../agent-triage/risk.md) for the agreed scope.
- **Acceptance criteria**: the settled `AC1`, `AC2`, ... list replaces the old one. A criterion keeps its number when only its wording changed.
- **Seams under test**: the seams the user confirmed, one line each with what it catches, replacing `to be agreed`. `agent-tdd` and `agent-implement` treat this list as agreed. When the conversation confirmed none, propose the fewest and highest existing seams that cover the criteria, and get the user's confirmation before you publish.
- **Decisions**: one line per settled decision, each with its reason: "Issuing has no limiter: only admins reach the route." A decision without a reason reads like an oversight, and the next agent "fixes" it. Link ADRs and `GLOSSARY.md` entries instead of restating them.
- **Must stay unchanged**: the neighbouring behavior you saw in the code that this change could break.
- **Out of scope**: in an existing brief, add or remove only what this session changed.
- **Readiness**: `ready-for-agent`, followed by the mark the calling skill names, like `(lplan)`.

A choice the conversation left open is a question for the user, never a decision you write down for them. The discussion itself stays out of the brief.

## 3. Write the execution plan

For Low and Medium risk, write an **execution plan** while the code is still in your context, so the executor follows it instead of rediscovering the code. High and Critical changes get no plan: the planner's tier runs `agent-implement` and dispatches from its own reading.

The brief is the contract; the plan is a dated route to it. The plan therefore names files and lines, and records the commit they were read at. It goes in its own comment after the brief, or in its own section of a spec file. Update an existing plan in place.

```markdown
## Execution Plan

**Read at:** <full SHA of the commit you read>
**Reuse:** <existing functions, components or helpers, as `file:line`>
**Traps:** <debt not to copy, with the clean pattern to copy instead; shared callers the change reaches>
**Repo rules at stake:** <the two or three rules this change could break, each with a link>

1. **<Outcome of the step>** (AC1, AC2)
   - Files: `path`, `path`
   - Copy: `path:line`, <what to take from it>
   - Test: <seam, and the case that goes red first>
   - Check: `<command>` → <expected result>
```

Write one to five steps. Each is a vertical slice that ends green in its own commit. State the outcome and the pattern, and leave the code to the executor. A pattern to copy passes the repo's lint and typecheck with no suppression.

Done when every criterion belongs to a step, and you have opened every path and confirmed that every command exists.

## 4. Cold read

Before publishing, give the drafts to one fresh subagent of your family's executor tier. Its prompt holds only the repo path, the drafted brief and the plan, with this task:

> You will implement this. Edit nothing. Read the code it names, then list every point where you would have to guess: a missing value, an unclear term, a step that does not match the code, a choice with two reasonable answers. Quote the line each point comes from.

Fill each gap that is a fact from the code. Put each gap that is a decision to the user. Where the executor may choose freely, leave it open. Done when every listed point is filled, decided or left open on purpose. When your client cannot start a subagent on that model, skip this step and say so in your reply.

## 5. One list of criteria

When the ticket body has its own acceptance criteria, first check that each one is covered by an `AC` in the brief or was dropped by a settled decision; ask about any that is neither. Then replace the contents of that section with `See the Agent Brief below.` and leave the rest of the body as it was.

Fetch the current body right before editing it, and change only that section.

## 6. Label and check

Put the `ready-for-agent` label on the ticket in place of its previous state label. Then read the ticket back with the read command in `docs/agents/issue-tracker.md`.

Done when the ticket holds one brief, its every section matches the settled decisions, a Low or Medium ticket holds one execution plan, and no second list of criteria remains. Give the user the ticket link and the session to start: a fresh `/agent-implement` on the executor tier when there is a plan, on the planner's tier when there is none.
