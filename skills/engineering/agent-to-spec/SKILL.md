---
name: agent-to-spec
description: Write the spec, an Agent Brief on the ticket, from decisions already settled in this conversation. Use when a planning session (agent-lplan, agent-grilling) ends with the user's go-ahead, or the user asks to turn the discussion into a spec.
---

The **spec** is the Agent Brief, and the ticket holds exactly one. Synthesize it from what this conversation settled. `agent-implement` and the reviewers start in a fresh session and see only the ticket, so whatever the spec leaves out is lost.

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
- **Out of scope**: in an existing brief, add or remove only what this session changed.
- **Readiness**: `ready-for-agent`, followed by the mark the calling skill names, like `(lplan)`.

A choice the conversation left open is a question for the user, never a decision you write down for them. The discussion itself stays out of the brief.

## 3. One list of criteria

When the ticket body has its own acceptance criteria, first check that each one is covered by an `AC` in the brief or was dropped by a settled decision; ask about any that is neither. Then replace the contents of that section with `See the Agent Brief below.` and leave the rest of the body as it was.

Fetch the current body right before editing it, and change only that section.

## 4. Label and check

Put the `ready-for-agent` label on the ticket in place of its previous state label. Then read the ticket back with the read command in `docs/agents/issue-tracker.md`.

Done when the ticket holds one brief, its every section matches the settled decisions, and no second list of criteria remains. Give the user the ticket link.
