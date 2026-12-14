---
name: agent-triage
description: Move issues and external PRs through a state machine of triage roles, categorise, verify, grill if needed, and write agent-ready briefs.
disable-model-invocation: true
---

# Triage

Move issues on the project issue tracker through a small state machine of triage roles.

If this repo treats external pull requests as a request surface (see the issue-tracker config), triage covers them too: **a PR is an issue with attached code**, using the same roles, same states, and same machine, with a few deltas marked "for a PR" below. Resolve a bare `#42` to an issue or PR per the tracker config.

Follow global and repository attribution rules when posting issues and comments.

## Reference docs

- [AGENT-BRIEF.md](AGENT-BRIEF.md): how to write durable agent briefs
- [OUT-OF-SCOPE.md](OUT-OF-SCOPE.md): how the `.out-of-scope/` knowledge base works

## Roles

Three **category** roles:

- `bug`: something is broken
- `enhancement`: new feature or improvement
- `debt`: existing code breaks a rule or carries an outdated pattern that agents will copy (filed by `garden` or `agent-retro`)

Five **state** roles:

- `needs-triage`: maintainer needs to evaluate
- `needs-info`: waiting on reporter for more information
- `ready-for-agent`: fully specified, ready for an AFK agent
- `ready-for-human`: needs human implementation
- `wontfix`: will not be actioned

For a PR, the same states read against the attached code: `ready-for-agent` means a brief is attached and an agent should take the next step on the diff; `ready-for-human` means it's ready for a human to merge.

Every triaged issue should carry exactly one category role and one state role. If state roles conflict, flag it and ask the maintainer before doing anything else.

These are canonical role names. The actual label strings used in the issue tracker may differ. The mapping should have been provided to you. If not, tell the user to run `/agent-setup`.

State transitions: an unlabeled issue normally goes to `needs-triage` first; from there it moves to `needs-info`, `ready-for-agent`, `ready-for-human`, or `wontfix`. `needs-info` returns to `needs-triage` once the reporter replies. The maintainer can override at any time; flag transitions that look unusual and ask before proceeding.

## Invocation

The maintainer invokes `/agent-triage` and describes what they want in natural language. Interpret the request and act. Examples:

- "Show me anything that needs my attention"
- "Let's look at #42" (issue or PR)
- "Move #42 to ready-for-agent"
- "What's ready for agents to pick up?"

## Show what needs attention

Query the issue tracker and present three buckets, oldest first:

1. **Unlabeled**: never triaged.
2. **`needs-triage`**: evaluation in progress.
3. **`needs-info` with reporter activity since the last triage notes**: needs re-evaluation.

When PRs are in scope, include external PRs in these buckets and tag each line `[PR]` or `[issue]`. Discovery surfaces only *external* PRs (the tracker config defines who counts as external), so a collaborator's in-flight PR is not triage work. This filter is discovery-only; an explicitly named PR is always triaged regardless of author.

Show counts and a one-line summary per item. Let the maintainer pick.

## Triage a specific issue or PR

1. **Gather context.** Read the full issue or PR (body, comments, labels, author, dates; for a PR, the diff too). Parse any prior triage notes so you don't re-ask resolved questions. Explore the codebase using the project's domain glossary, respecting ADRs in the area. Run two checks against the codebase: (a) **redundancy**: search for an existing implementation of the requested behavior by domain concept (not just the request's wording), and report where you looked. If found, it's an already-implemented `wontfix` (step 5). (b) **prior rejection**: read `.out-of-scope/*.md` and surface any that resembles this request.

2. **Assess and recommend.** Run the **assessment** (below) on the issue as it stands: its size first, then its readiness. Assign [risk](risk.md) by consequence. Include the level, failure scenario and checks in your recommendation and any triage notes or brief. Risk is independent of tracker labels. Open with a **plain summary** in the maintainer's language: two to four short sentences that a newcomer to this code follows. Say what the ticket is about from the user's point of view, then what the work requires. Use domain words from the glossary, and explain any code name you mention. Then give the assessment result, your category and state recommendation with reasoning, and a brief codebase summary relevant to the request (including whether it's already implemented). Wait for direction.

3. **Verify the claim.** Before any grilling, check that the claim holds up. For a bug, reproduce it from the reporter's steps. For `debt`, confirm the pattern still sits at the cited locations and recount it: counts drift as code changes. For a PR, confirm the diff does what it claims: check it out, run the relevant tests or commands. Report what happened: confirmed (with code path), failed, or insufficient detail (a strong `needs-info` signal). A confirmed verification makes a much stronger agent brief.

4. **Route by the assessment.**
   - **Too large:** recommend `/agent-to-tickets` to split the issue into slices, and stop. Each new ticket is triaged on its own; this one gets no brief.
   - **`needs-grill`:** post triage notes (template below) with the open questions under "What we still need", keep `needs-triage`, and offer the maintainer both planning skills, recommending one. Both start from those questions and write the brief. Stop here.
     - `/agent-lplan`: proposes answers for the maintainer to accept. Recommend it when the codebase answers most open questions: how to build it, where it lives, which pattern fits.
     - `/agent-grill-with-docs`: asks questions for the maintainer to answer. Recommend it when only the maintainer knows the answers: requirements, scope, new domain terms.
   - **`needs-info`:** go to step 5 with `needs-info`.
   - **`ready-for-agent`:** go to step 5.

5. **Apply the outcome:**
   - `ready-for-agent`: post an agent brief ([AGENT-BRIEF.md](AGENT-BRIEF.md)), with numbered criteria `AC1`, `AC2`, ..., `Seams under test: to be agreed`, and `Readiness: ready-for-agent`.
   - `ready-for-human`: same structure as an agent brief, but note why it can't be delegated (judgment calls, external access, design decisions, manual testing).
   - `needs-info`: post triage notes (template below) with the missing facts as questions.
   - For `wontfix`, close the issue, with the comment depending on *why*:
     - **Already implemented**: the change already exists in the codebase. Point to where it lives; do **not** write to `.out-of-scope/` (that KB is for *rejected* requests, not built ones).
     - **Rejected (bug)**: give a polite explanation, then close.
     - **Rejected (enhancement)**: write to `.out-of-scope/`, link to it from a comment, then close ([OUT-OF-SCOPE.md](OUT-OF-SCOPE.md)).
   - `needs-triage`: apply the role. Optional comment if there's partial progress.

## Assessment

Step 2 judges the issue itself, before any brief exists.

**Size.** The issue is too large when it needs more than one PR, or bundles more than one independent user story. One issue is one vertical slice: one `agent-implement` branch, one PR.

**Readiness.** Answer each check from the issue, its thread and the codebase:

- every behaviour the issue asks for can become one observable acceptance criterion a test or a reviewer can check;
- every domain term it uses is defined in `GLOSSARY.md` or in the issue;
- no design question is left open: one obvious way to meet each behaviour, or a decision already recorded;
- the reporter's side is complete: steps to reproduce, the expected result, the environment, where they apply.

The result follows from the failing checks:

- all pass: `ready-for-agent`;
- any of the first three fails: `needs-grill`, with each open question listed;
- only the last fails: `needs-info`, with each missing fact listed.

The result is a recommendation; the maintainer confirms the label.

## Quick state override

If the maintainer says "move #42 to ready-for-agent", trust them and apply the role directly. Confirm what you're about to do (role changes, comment, close), then act. Skip grilling. If moving to `ready-for-agent` without a grilling session, ask whether they want to write an agent brief.

## Needs-info template

```markdown
## Triage Notes

**What we've established so far:**

- point 1
- point 2

**What we still need from you (@reporter):**

- question 1
- question 2
```

Capture everything resolved during grilling under "established so far" so the work isn't lost. Questions must be specific and actionable, not "please provide more info".

## Resuming a previous session

If prior triage notes exist on the issue or PR, read them, check whether the reporter has answered any outstanding questions, and present an updated picture before continuing. Don't re-ask resolved questions.
