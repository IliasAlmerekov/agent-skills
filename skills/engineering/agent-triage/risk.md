# Change risk

Choose the highest credible consequence. Record the failure and the checks that would expose it. Reassess when scope changes. All levels keep project checks and both reviews.

| Level | Trigger | Evidence |
| --- | --- | --- |
| Low | Copy, docs or styling with no behavior change | Check the affected output, links or rendering. |
| Medium | Ordinary product behavior or API changes | Use TDD and exercise the changed scenario through its public interface. |
| High | Permissions, payments, migrations or shared state with serious failure consequences | Add negative cases, concurrent or repeated requests where state can collide, and a rollback check in an isolated environment. |
| Critical | Irreversible data loss or a change that cannot safely be rolled back | Include High checks. Rehearse recovery on disposable data and verify restored contents. Require explicit human approval before the irreversible operation. |

Use Medium for uncertain behavior until you can establish the impact. Mark missing evidence as unverified. Never rehearse against live data.
