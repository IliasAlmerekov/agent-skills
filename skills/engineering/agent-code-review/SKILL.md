---
name: agent-code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along three axes: Standards (does the code follow this repo's documented coding standards?), Spec (does the code match what the originating issue/spec asked for?) and Bugs (logic errors, each verified before it is reported). Runs the reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Three-axis review of the diff between `HEAD` and a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?
- **Bugs**: does the diff introduce a logic error? Only hypotheses that survive a verifier are reported as bugs.

All axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/agent-setup`.

## Manual second pass

For `second-pass`, the user must start a fresh session. Verify the actual model family differs from the code author's family, including for all review subagents. If the families overlap or this session saw implementation or first-review reasoning, request a clean review with another family. If the family is unknown, ask the user to confirm it. Keep the pass pending until these conditions hold.

Replace steps 1 and 2 with this check. Resolve the supplied base and head SHAs, check that HEAD matches the supplied head and the base is its ancestor. Use a clean checkout and a nonempty `git diff <base> <head>`. Stop on mismatch. Use only the original ticket, accepted criteria, standards and pinned diff as review inputs. Trace relevant code at those revisions. Omit commit lists from every brief and skip prior discussion, review reports and implementation history. Report both SHAs and reviewer family with the findings. Return fixes to the implementation session.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside the parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries two baselines: the **hard baseline** and the **smell baseline**.

The **hard baseline** holds hard violations, never judgement calls. A repo turns one off only by naming it explicitly in `CODING_STANDARDS.md`; silence keeps it on. Skip any item tooling already enforces.

- **Comments**: code carries its intent in names, types, and structure. A comment is allowed in three shapes only: a doc comment on a public API; a lint or type suppression with its reason (`// eslint-disable-next-line rule -- reason`); a link to an external constraint code cannot express (a vendor bug URL, a spec section). Any other comment is a violation, including one that explains a workaround such as a `setTimeout` (fix the root cause instead). `TODO`/`FIXME` is a violation: the follow-up belongs in an issue.
- **Bare suppression**: a lint or type suppression with no reason attached.
- **Allowlist growth**: the diff widens the allowlist of a banned API (a new file under the exempt library directory that uses it, a new path in the rule's exemption). The linter passes this by design, so review is the only gate.

The **smell baseline** is a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: the diff adds an abstraction, option, dependency, or hook with no current requirement. Show what can be removed or reused and which behavior and checks the smaller change must preserve.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn the sub-agents in parallel

Issue the Standards, Spec and Bugs hunter calls together, in the foreground, and aggregate the reports they return.

**Standards sub-agent prompt** should include:

- The full diff command. Include the commit list only outside a manual second pass.
- The list of standards-source files you found in step 3, **plus the hard baseline and the smell baseline from step 3** pasted in full (the sub-agent has no other access to them).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); (b) every hard-baseline violation: name the item and quote the hunk; and (c) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, hard-baseline breaches are always hard unless `CODING_STANDARDS.md` explicitly turns the item off, and baseline smells are always judgement calls that a documented repo standard overrides. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** should include:

- The diff command. Include the commit list only outside a manual second pass.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding, and cite its acceptance criterion id (`AC2`) when the spec numbers them. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 4b. Bugs axis: hunters, then verifiers

The Bugs axis finds logic errors that neither Standards nor Spec looks for. It runs in two stages, every sub-agent in a fresh context window. Each one gets only the diff command and the spec; the implementer's summary and reasoning stay out. In Claude Code, spawn hunters and verifiers with `model: "sonnet"`: each works on one narrow question. The Standards and Spec sub-agents inherit the session model.

**Stage 1: hunters.** Inspect the diff and affected callers. Launch only matching hunters alongside Standards and Spec, even for one changed line. Combine overlapping questions and report the selected roles. For prose-only edits with no behavior or contract impact, report Bugs as inapplicable.

- **Logic** for changed decisions, calculations, empty inputs and boundary cases.
- **State** for asynchronous work, stale results, cancellation, retries and competing writes.
- **Data** for storage, transaction boundaries, migrations, partial failure and lost updates.
- **Security** for input validation, authorization, secrets and tenant isolation.
- **Compatibility** for changed contracts, existing callers, old records and configuration.
- **Regression** for shared paths, removed branches and previously supported scenarios affected by the diff.

Hunter brief: "Report at most 8 hypotheses. Each: id, file:line, the failure in one sentence, the concrete input or sequence that triggers it, and the expected vs actual result. Report only failures this diff causes. The failing line may be outside the diff when a changed contract breaks unchanged code; then cite both the failing line and the changed line that causes it. Leave out anything a linter or the typechecker catches, style, and pre-existing issues. Zero hypotheses is a valid answer."

**Between stages.** Merge hypotheses that describe the same failure. When more than 10 remain, keep the 10 with the most severe consequence and list the rest under "Not verified".

**Stage 2: verifiers.** Spawn one verifier per hypothesis, in parallel. Give it only that hypothesis, the diff command and the spec. Its brief: "Try to refute this hypothesis. Read the real code paths, including callers and guards outside the diff. Leave the working tree untouched. Return CONFIRMED only with evidence: a step-by-step trace through real code with file:line at each step, or a reproduction you ran. Return PLAUSIBLE when the trigger is real but you could not demonstrate it, and REFUTED with the guard or path that prevents it."

When a hypothesis can only be confirmed by running code, spawn that verifier with `isolation: "worktree"`: it writes the failing test there and returns the test's code and its failing output as text. A test left in the main working tree would block the next commit through the global `commit-gate` hook.

Report the count of distinct REFUTED hypotheses for retro, then omit their details. List each failing test a verifier returned as a proposed regression test.

### 5. Aggregate

Present the reports under `## Standards`, `## Spec` and `## Bugs` headings, verbatim or lightly cleaned. Under `## Bugs`, list CONFIRMED first with their evidence, then PLAUSIBLE marked as such, then "Not verified" if any. Do **not** merge or rerank findings, because the axes are deliberately separate (see _Why separate axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why separate axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

- Code that matches the spec and the standards but breaks on an empty list → **Standards and Spec pass, Bugs fail.**

Reporting them separately stops one axis from masking another.
