---
name: agent-implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets. You are the dispatcher: an executor subagent writes the code, reviewer subagents review it, and you brief, check, and route between them. In a **direct run** (step 1) you are the executor too.

## 1. Spec and branch

If the user passes a ticket reference, fetch it with the read command in the repo's `docs/agents/issue-tracker.md` and state its title before starting. That command returns the comments too. An Agent Brief comment is the spec: its desired behavior and acceptance criteria outrank the ticket body. If the reference is ambiguous, ask.

Before dispatching, put the work on its own branch: keep the current branch when it is unmerged, not the default branch, and already holds the ticket's prerequisites; otherwise branch from the up-to-date default branch. Follow the repo's branch rules (`AGENTS.md`), including its worktree policy.

When the ticket holds an **Execution Plan** and the risk is Low or Medium, the plan is your dispatch brief. Run `git diff --stat <Read at SHA> HEAD -- <files the plan names>`. For each file that changed, or for all of them when the SHA is unknown, reread the code and correct the plan's references. Read beyond the plan only where a step needs it. The Agent Brief wins wherever the two disagree.

Without a plan, read enough of the code to write the **dispatch brief**: this run's working order for the executor. It differs from the issue's Agent Brief, which stays durable and names no files; the dispatch brief names `file:line`. Done when you can name the code paths the spec touches, the existing pattern the change should copy, and the tests that show the house style.

Choose the smallest change that satisfies the brief and preserves existing behavior. Trace affected callers, tests, fixtures, and config before choosing the scope. For a bug, check all callers of the affected function and fix the root cause where the behavior is shared. Prefer the project's existing code and conventions, then a standard library or platform feature, then an installed dependency. Write new code for what remains. Keep validation, error handling, security, and accessibility intact.

The executor copies whatever pattern the dispatch brief names, so the pattern must be **clean**: it passes the repo's lint and typecheck with no suppression or baseline entry, and breaks nothing in the `agent-code-review` hard baseline. When the nearest pattern is debt, name it in the dispatch brief as a trap ("don't copy `X`; copy `Y`"). When no clean pattern exists, tell the user before dispatching.

Pick the **proof** for each acceptance criterion from the kind of change (see **Proof** below), and read `docs/agents/verification.md`: the Exec prefix, the Autofix and Lint commands, where the tests live, how to start and drive the app, the property-testing library, and the checks a human makes. When the file is missing, ask the user once and offer to write it from the `agent-setup` template. When it has no Checks section, take the Autofix and Lint commands from the repo's scripts (`package.json` or `composer.json` scripts, a `Makefile`, the CI workflow); when the repo has none, ask the user once. Done when every criterion has a proof.

Check the brief against [change risk](../agent-triage/risk.md), including older briefs with no risk field. Put the level, failure and required checks in the dispatch brief and report. Run those checks alongside criterion proofs and repeat affected checks after fixes.

Choose who writes the code. Only Low and Medium qualify for a direct run, in either of two cases:

- the ticket holds an Execution Plan;
- the change is **small**: one source file, about 30 changed lines, and no user scenario.

In a direct run, write the code yourself with `agent-tdd`, one plan step at a time, each with its check green and its own commit before the next. The executor rules in step 2 bind you: where the executor returns a question, ask the user. Then continue at step 3 against your own work, and run the simplify pass and the fixes of step 6 yourself. The reviewers stay fresh subagents.

Stop a direct run when the code contradicts the brief, or when the same check still fails after two fix attempts. Commit nothing broken; tell the user the step, the failing output and what you tried, and recommend continuing on a higher-tier model.

Every other change goes to an executor.

## 2. Executor

Spawn one background `general-purpose` agent with `model: "gpt-6.1-terra"` and `reasoning_effort: "medium"` as the executor when running in Codex. The dispatch brief is its whole context, so it carries:

- repo path, branch (it stays on it: no new branch, no worktree, no stash), how commands run (the Exec prefix from `docs/agents/verification.md`), and the skills to load: the language skills and `agent-tdd`;
- the spec pointer (the read command), that the Agent Brief is the contract, and which parts are already done elsewhere;
- the code paths and the pattern to copy as `file:line`, and the test harness to use, by name;
- the smallest complete change, what it reuses, and the callers and checks it must cover;
- the traps you found: debt patterns not to copy, shared call sites that must stay unchanged, adjacent tickets that are out of scope;
- open decisions: the executor settles a choice that stays inside the change and lists it in the report; it stops and returns a question when a choice changes behavior a user sees, a public API, or a stored data shape;
- `agent-tdd` questions: wherever `agent-tdd` says to ask the user (a seam, a test that looks wrong, a change to an existing test), the executor stops and returns the question;
- lint and type rules: the executor changes the code until each rule passes; adding a suppression comment or a baseline entry is a stop-and-ask decision, like the ones above;
- the acceptance criteria, each covered by a test that goes red on the base code and green after the fix, with the red output recorded;
- the proof per criterion, the facts from `docs/agents/verification.md`, and the **Proof** section below, pasted in full, plus whether the user asked for artifacts;
- typecheck and single test files while working; before every commit, the Autofix command and then the Lint command on the changed files, committing only on a clean lint; the repo's full verification once at the end;
- commit rules (message convention, changelog, no attribution), a clean tree, no push;
- the report: commit hashes, each criterion with its test and its proof result (the proof kind, what was run, what was observed, or `unverified` with the reason), red and green evidence, every verification command with pass/fail, decisions the spec left open, and the **Touched tests** list from `agent-tdd`.

When the executor returns a question, put it to the user and send the answer back with SendMessage.

## 3. Check the report against the branch

The report is a claim. Check it with `git log <default>..HEAD`, `git status`, `git diff --check <default>...HEAD`, and the diff of the source files. Then run the Lint command and the repo's full verification yourself: the report's pass/fail lines are claims too. Done when every claimed commit, file, and fix is on the branch, every criterion carries a proof result, and your own Lint and verification runs pass. Tell the user about each `unverified` criterion before review; it counts as not done.

## 4. Simplify

Send the executor a simplify pass with SendMessage. The executor remembers what it tried and abandoned; a fresh reviewer sees only the result, so this pass belongs to the author. Paste this, pointed at the whole `git diff <default>...HEAD`, not the last commit:

> Reread everything you changed on this branch as one piece of work, and make it simpler. Code that fit halfway through may not fit the finished change. Share code that two places now repeat. Delete code that is now dead, and leftovers from attempts you abandoned. Redo each shortcut you took properly.

Bound it in the same message:

- behavior stays: every test stays unchanged and green;
- edits stay inside the branch diff; debt seen outside it goes in the report as a `debt` candidate, untouched;
- one commit, after the Autofix and Lint commands, in the repo's message convention;
- the report: each simplification with its reason, or "nothing to simplify", and the `debt` candidates.

Check its report as in step 3, and rerun the proof of each criterion whose code paths the commit touched. Done when the commit is on the branch, your own Lint and verification runs pass, and every touched criterion carries a fresh proof result.

## 5. Review

Call the Skill tool with "agent-code-review", with the default branch as the fixed point, and tell it to run its reviewer subagents with `model: "gpt-6.1-terra"` and `reasoning_effort: "medium"` when running in Codex. Reviewers are fresh agents, never the executor.

Show every axis to the user, then sort the findings: defects, spec gaps and CONFIRMED bugs get fixed, each with the regression test the verifier proposed; each PLAUSIBLE bug and each judgement call you leave gets named with its reason.

## 6. Fixes

Send the findings to fix to the executor with SendMessage, so it keeps its context: each finding, what done looks like, what to leave alone, and the checks to rerun. It commits review fixes as separate commits on the same branch.

Check its report again as in step 3. Fix a leftover too small to brief (a whitespace line) yourself, in its own commit. Rerun the proof of each criterion whose code paths the fixes touched; the other criteria keep their proof result. Done when the tree is clean, `git diff --check` is empty, your own verification run passed after the last code change, and every criterion the fixes touched carries a fresh proof result.

Report to the user in the shape of the [`agent-tdd` Report](../agent-tdd/SKILL.md#report) section (problem, solution, one example, files), then add the facts only this run has: commits, what each finding became, verification results (each `unverified` criterion named), the `debt` candidates from the simplify pass, and how to test the change. Push and open a PR only when asked.

### Manual second review

After the automatic first review and fixes, give the user this handoff. The user starts a clean session in another model family. Never launch the second pass yourself. Name the family that wrote the code, including delegated work. A different GPT version or client still counts as GPT. For GPT use Claude or Gemini, for Claude use GPT or Gemini, for Gemini use GPT or Claude.

```text
/agent-code-review second-pass base=<merge-base SHA> head=<HEAD SHA> author-family=<family>
Spec: <original ticket and accepted requirements including numbered criteria>
Standards: <repo standards paths>
```

Resolve the merge base against the actual default branch. Exclude implementation notes, commit messages and first-pass findings. Keep the second pass pending until the user returns a report for this range from another family. Apply confirmed fixes in the implementation session, rerun affected proofs and project checks, and have the independent reviewer check the fixes. After two unsuccessful fix rounds, report the remaining failure and ask the maintainer to decide. Before shipping, require both reviews for every risk level and explicit push authorization. After opening a PR, use `agent-ci` to follow its checks.

## Proof

Tests in the red → green loop prove the code; the **proof** shows the change does what the criterion says. Pick it from the kind of change; a change of several kinds takes every proof that applies.

- **User scenario changed** → **runtime proof**. Start the app and walk the scenario the way the user does, through the **Drive** named in `verification.md`: Playwright run by `npx playwright` for a browser UI, a real HTTP request for an API, the command itself for a CLI (stdout, exit code, files written), `tmux send-keys` and `tmux capture-pane` for a TUI, the simulator for a device. Drive `manual` sends the criterion straight to the human check.
- **Algorithm changed** → **property proof**. Property-based tests over generated inputs, with the property-testing library from `verification.md` (fast-check, Eris, Hypothesis), plus explicit edge cases: empty, one element, the maximum, each boundary, invalid input. These tests are committed.
- **Refactor, behavior unchanged** → **differential proof**. Run the old and the new implementation on the same generated inputs and assert equal output. The old implementation comes from the default branch and serves only as the oracle.

Runtime and differential scripts live in `<tmpdir>/evidence/<branch>/` and stay out of the repo: the oracle is dead code there. When the repo already uses Playwright, offer the runtime script as an e2e test instead; never add Playwright to the repo for the proof alone.

The proof result is text: per criterion, the proof kind, what was run, and what was observed ("opened `/cart`, added an item, the badge shows 1"; "1,000 generated carts, total equals the sum of lines"). Capture artifacts only when the user asks, at dispatch or later: a screenshot of the end state per UI criterion, a video for a flow longer than 3 steps or an animation, the request and trimmed response for an API criterion. A later request reruns the same script with capture on, so keep the scripts until the PR merges.

When a criterion cannot be proven (the stack won't start, no test login, Drive `manual`), mark it `unverified` with the reason. An `unverified` criterion is not done until the human confirms it in the PR.
