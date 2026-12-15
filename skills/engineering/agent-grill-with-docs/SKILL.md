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

## Write the spec

When the user confirms shared understanding, call the Skill tool with "agent-to-spec". The readiness mark is `(grilled)`.
