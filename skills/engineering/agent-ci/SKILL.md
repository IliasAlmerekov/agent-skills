---
name: agent-ci
description: Monitor a pull request through CI, diagnose failed checks and verify authorized fixes on the latest head.
---

# Follow a pull request

1. Resolve the PR, repository, source branch and current head SHA. Use the project's CI provider. On GitHub inspect `gh pr view <pr> --json headRefOid,headRefName,statusCheckRollup` and `gh pr checks <pr> --watch`. Record the initial SHA and any repair rounds already attempted for this incident.
2. Wait for checks to finish. Re-read the PR head and check results after each wait and before reporting success. If the head moves, discard stale results and follow the new SHA. Missing, pending, cancelled, inaccessible or unexpectedly skipped checks need an explanation before declaring success. Report a blocker when required checks cannot start or require human action.
3. For each failure inspect the failed job's actual logs and confirm its head SHA. On GitHub use the run linked from the check and `gh run view <run-id> --log-failed`. Separate regressions caused by this change from existing failures and infrastructure errors. Retry a proven transient failure once when authorized. Report unrelated failures with evidence.
4. For a regression, reproduce locally, fix the cause within scope and run affected proofs plus project checks. Never weaken a test, threshold or workflow to pass CI. Run `agent-code-review` on the fix, then use the [manual second review](../agent-implement/SKILL.md#manual-second-review) for the new diff. Pause for the independent report. Resume only with matching review evidence and push authorization. Check the branch and remote SHA again before pushing. If either changed, reassess the new diff first.
5. After pushing, resume at step 2. Limit automatic repairs to two rounds per incident across pushes and sessions. On a pause record the PR, SHA, failed jobs, attempts and next action. After two failed repairs, give the maintainer the logs and remaining blocker.

Report the final SHA, check outcomes and repair count. Leave manual checks and merge to the human.
