---
name: agent-tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at pre-agreed seams.** Before writing any test, write down the seams under test and confirm them with the user. No test is written at an unconfirmed seam. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Test criteria in the ticket's Agent Brief or acceptance list are already agreed seams: write them down and proceed. So is the brief's **Seams under test** list once `agent-grill-with-docs` or `agent-lplan` has filled it. While that list reads `to be agreed`, the public interfaces the acceptance criteria name still count as agreed; only seams beyond them are open. Ask only about seams the ticket leaves open.

Ask: "What's the public interface, and which seams should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), call the Skill tool with "agent-codebase-design" for the vocabulary. It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms, and it is a reference to consult, not a session to run.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **Prove the red.** Run the new test and show it failing for the expected reason, the assertion, before writing any implementation. An import or syntax error is not red.
- **Green touches production code only.** If a test looks wrong during green, stop and tell the user. The test stays exactly as written.
- **Existing assertions are frozen.** Add new tests freely, including to an existing test file. A line of a test that existed before this task changes only with the user's explicit approval, and every such change goes under **Touched tests** in the report. A global `protect-tests` hook enforces the same rule: when it blocks an edit, ask the user.
- **Name tests after acceptance criteria.** When the brief numbers its criteria, start the test name with the id: `AC2: empty name shows the error`.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `agent-code-review` skill), not the red → green implementation cycle.

## Report

When the work is done, end with a **plain-language report** to the user. Skip it when you run as an executor inside `agent-implement`: the dispatcher reports instead, in this same shape. Write in the user's language, in full plain sentences a newcomer to this code could follow; terse chat styles pause for this report. Five parts, in order:

1. **Problem**: what was wrong or missing before the change, from the user's point of view, before any solution word.
2. **Solution**: what changed and why that fixes the problem, without jargon the problem part didn't introduce.
3. **Example**: one concrete case walked through before and after ("a cart with 2 items showed a total of 0; now it shows 24.90").
4. **Files**: every file touched, one per line, each with a few words on what changed in it.
5. **Touched tests**: every test that existed before this task and was changed, skipped or deleted, with its path and the user's approval. Write "none" when there are none.
