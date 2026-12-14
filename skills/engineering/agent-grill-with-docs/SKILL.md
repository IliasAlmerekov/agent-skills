---
name: agent-grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

Call the Skill tool twice, for "agent-grilling" and "agent-domain-modeling".

When the issue carries triage notes, their "What we still need" questions are the first branches of the design tree.

Write each question's brief (grilling's step 1) as a **re-pitch**: plain bullets in ASD-STE100 Simplified Technical English, in the project glossary's ubiquitous language, so a reader who has not seen the code follows it:

- **What we fix**: the thing under change, in one line.
- **Problem**: what goes wrong today, and why it matters.
- **Proposal**: the fix you recommend, and why.
- **Options**: each alternative in one line, with its main cost.

Recommend the smallest proposal that satisfies the requirements settled so far. Ask about any open requirement that could change the scope or make a larger design necessary.

Then post the options through `AskUserQuestion` as grilling describes.

## Update the brief

When the user confirms shared understanding, update the issue's Agent Brief comment in place, in the format of the `agent-triage` skill's [AGENT-BRIEF.md](../agent-triage/AGENT-BRIEF.md). With no brief on the issue, post one in that format. For a spec file instead of an issue, update the brief section of that file.

- **Risk**: update the [level, failure and checks](../agent-triage/risk.md) for the agreed scope.
- **Acceptance criteria**: the settled `AC1`, `AC2`, ... list replaces the old one. A criterion keeps its number when only its wording changed.
- **Seams under test**: the seams the user confirmed, one line each with what it catches, replacing `to be agreed`. `agent-tdd` and `agent-implement` treat this list as agreed.
- **Decisions**: one line per settled branch of the design tree, linking ADRs and `GLOSSARY.md` entries instead of restating them.
- **Out of scope**: add or remove only what this session changed.
- **Readiness**: `ready-for-agent (grilled)`.

The discussion itself stays out of the brief. Done when the issue holds one brief whose every section matches the confirmed decisions.
