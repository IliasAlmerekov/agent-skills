---
name: agent-retro
description: "Conduct a retrospective on a coding session."
disable-model-invocation: true
---

The user has asked for a **retrospective**. You are suggesting improvements to the coding agent's **environment** to improve future runs.

## Steps

1. Call the Skill tool with `agent-writing-for-agents` for the writing style guide.

2. Read the primary sources for the session the user specifies. This may mean searching through session logs on this machine. If the user doesn't specify a session, default to the current one.

   When the session's work became a PR, also read the review comments it received from automated reviewers and humans (`gh pr view <n> --comments`, `gh api repos/{owner}/{repo}/pulls/<n>/comments`). Each valid finding there is a mistake that escaped every earlier stage. Treat it as a session mistake in step 3, and name the stage that should have caught it: `agent-tdd`, a `agent-code-review` axis, or a hook.

3. Look for candidates for improvement in these categories.

- **Navigation**: how easy was it for the agent to find the right files? Are there hidden dependencies between files? Would a **navigation pointer** make it easier? _Use when_ the session took a long time to find a piece of information.
- **Automated checks**: are there automated checks that could catch errors the agent made? Linting, typing, tests, filesystem linters? Read the repo's own check command first (its `package.json`/build-tool `lint`/`check` scripts, its CI workflow), so a check that already exists but sits unwired or silently broken is the finding, not a reinvention. A repo with no **guardrail** (no pre-commit hook and no CI job running its lint/typecheck/test command) is itself a finding: an un-linted repo is a standing missed opportunity, not a neutral default. A new check switches on as an error at once; existing violations go into the tool's **baseline** (ESLint bulk suppressions `eslint-suppressions.json`, PHPStan `phpstan-baseline.neon`), and a **ratchet** in the guardrail fails when the baseline grows, so new code lands clean while old code is weeded over time. Every check you propose, in any category, carries a **root-cause message**: its error names why the pattern fails and the correct alternative (`useEffect is banned in product code: derive the value during render, or use useSubscription from src/lib`). The agent reads that message at the exact moment of the violation, so it is the cheapest place to steer; a bare "forbidden" invites the cheapest workaround (a suppression, a sibling API, a move into the exempt directory). _Use when_ the agent made a mistake an automated check could have caught, or the repo has no guardrail at all.
- **Coding standards**: should the **reviewer agent** be given a new rule to enforce? Should an existing rule be removed or clarified? Classify the violation first: a **mechanical** one (a fixed syntactic pattern, a banned API, an import shape, a file-location rule) gets a deterministic check, full stop: a custom rule in the repo's own linter, a new pre-commit hook, or a new CI job, whichever the repo's language and existing guardrail make cheapest. Default to building the check over writing the rule. Reserve `CODING_STANDARDS.md` for genuine **judgement calls** (cross-file consistency, "matches the surrounding style," anything no guardrail could ever substitute for). _Use when_ the reviewer agent failed to catch a mistake.
- **Nuance APIs**: did the agent produce slop with an API whose correct use depends on subtle context (`useEffect`, `setTimeout` as a sequencing fix, `any`, raw SQL strings)? Propose a ban on the first such case; a repeat is not required. The ban is a lint rule with an allowlist for the internal library directory that wraps the API (`src/lib/**`), so product code reaches it only through the wrapper: TS `no-restricted-imports`/`no-restricted-syntax`, PHP a PHPStan disallowed-calls rule. The repo owns the list of banned APIs. _Use when_ the agent misused an API that a safer wrapper or a simpler construct could replace.
- **Architectural boundaries**: did the agent import across a layer, or put code in the wrong place? Encode the boundary in the directory layout (`electron-main/` vs `electron-renderer/`, `domain/` vs `infrastructure/`), then guard the import graph in the guardrail: TS dependency-cruiser or `eslint-plugin-boundaries`, PHP deptrac. _Use when_ the agent crossed a layer or placed code outside the module it belongs to.
- **Copied debt**: did the agent copy a workaround or outdated pattern from existing code? Two findings: the source of the pattern is debt to weed, and a mechanical pattern also earns a check (see Nuance APIs and Coding standards). With the user's yes, file the debt as a ticket with the `debt` category. Use the `garden` format if that optional skill is installed. Otherwise include the rule, the affected code, and the proposed check or fix. _Use when_ the agent's mistake has a twin elsewhere in the codebase.
- **Comments**: did the agent keep writing comments the reviewer's hard baseline rejects (workaround explanations, `TODO`, bare suppressions)? A repeat earns a lint rule: TS `eslint-comments/require-description` and a custom `no-warning-comments` setup, PHP a PHP_CodeSniffer sniff. _Use when_ the same comment violation appeared more than once in the session or across reviews.
- **Global AGENTS.md**: are there any steering instructions that should be moved to coding standards (or automated checks) instead? _Use when_ the AGENTS.md file is particularly large - in the repo OR the user's global scope.
- **Tool economy**: did the agent make expensive tool calls that could be streamlined? Is there any custom tooling (CLI's, MCP's) that is particularly token-inefficient? A multi-step shell sequence the agent repeated, in one session or across sessions, becomes a script in the `scripts/` folder of the skill that runs it, with `--help` and a test beside it (`scripts/test_<name>.*`, run by hand: skills have no CI). Bash for a wrapper up to ~20 lines, python3 on the stdlib for anything with parsing or logic, Node only when an npm package is the point (Playwright). _Use when_ the agent made an expensive tool call, or repeated the same command sequence.
- **No-ops**: look for instructions in steering files that don't modify the agent's behavior. _Use when_ the steering files are large and unwieldy.
- **Information access**: look for opportunities to increase the agent's access to information. Teeing dev server logs, readonly access to third-party services. _Use when_ a crucial piece of information was not available to the agent.

4. Present these candidates to the user, in order of severity.

5. For a PR, save one local record under the repository's Git common directory at `agent-retro/<pr-number>.json`. Resolve the directory with `git rev-parse --git-common-dir`. Create the subdirectory as needed. Update the same record on reruns, preserving known evidence. Use the reviewed head SHA, or the final PR head after merge. Keep records out of tracked files. Use this shape:

```json
{"pr":42,"head":"<sha>","risk":"high","review_1_confirmed":3,"review_2_confirmed":1,"false_positives":4,"ci_failures":2,"escaped_bugs":1,"fix_iterations":2}
```

Count each distinct confirmed defect at its first discovery. Credit the second review only for new findings. Count refuted hypotheses as false positives, failed CI jobs by unique job ID, and confirmed defects first found after both reviews as escaped bugs. Count completed review or CI repair rounds once each. Use `null` for missing evidence, reserving zero for observed absence. On reruns replace counts from complete evidence instead of adding totals. Write a temporary file beside the record and atomically rename it into place. Report the saved path or any write failure.

From 30 records onward, summarize the latest 50 PRs by risk, showing sample sizes and excluding unknown values per metric. Identify recurring escapes, the share of second passes finding new bugs and repeated CI failures. Propose a specific test or check for the most frequent preventable failure.

## Reference

### Implementation vs Review

Remember that all work goes through two stages: implementation and review. The implementation agent has the most **context pressure**. They are responsible for exploration, writing code, and debugging failures.

The review agent has the least context pressure - it receives a diff, so no exploration needed. It often does not need to write code or debug.

This means that the review agent should be responsible for imposing coding standards, not the implementation agent.

### Files

You have access to several files in the repo:

- `CLAUDE.md`/`AGENTS.md`: these files are pushed to the context window of any agent working in this repo. They should be used incredibly sparingly, usually only for **navigation pointers** to other files.
- `CODING_STANDARDS.md`: this file is read during review, not implementation. Add **navigation pointers** to docs folders if the standards file gets more than 1,000 lines long.
- Docs: use docs as references files, pointed to by other files. Look for existing docs before writing new ones.
- Skills: use skills for docs (since their description goes into the agent's context window), or for user-invoked commands. Follow the advice in the `agent-writing-for-agents` skill.
