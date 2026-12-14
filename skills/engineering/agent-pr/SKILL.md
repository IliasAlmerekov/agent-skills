---
name: agent-pr
description: "Use when writing a PR body."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

When asked to publish, verify the [manual second review](../agent-implement/SKILL.md#manual-second-review) covers the final diff. After opening the PR, follow it with `agent-ci`. Drafting a body alone grants no permission to publish.

The repo's own PR format wins: when it has `.github/pull_request_template.md`, or its `AGENTS.md` prescribes a PR body, fill that and skip the template below.

Otherwise, use this template for writing the PR body:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- AC<n> <acceptance criterion>: <proof kind>: <proof result> <artifact link, only when captured>
- Bug fixed in review: <one-line failure>: covered by <regression test name>

**Human check:**

- [ ] <check from verification.md, or an unverified criterion>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md`.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

When the diff introduces or changes a state model (3 or more states with transitions), the Summary carries it as a Mermaid `stateDiagram-v2`:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: submit
    Submitted --> Approved: approve
    Submitted --> Draft: reject
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Concrete evidence that the change works, one line per acceptance criterion, so the human reviews results rather than lines of code.

Each line carries the proof result from the `agent-implement` report: the proof kind (runtime, property, differential) and what was observed. Without an `agent-implement` report, show the test that went red and then green, in pseudocode. An `unverified` criterion is listed as `unverified` with its reason. When the spec numbers its criteria, each line starts with the id (`AC2`), and every criterion gets a line: one with neither a test nor a proof result is `unverified`.

When review found CONFIRMED bugs, add one line per bug: the failure in one sentence and the regression test that now covers it.

The human confirms the change. Close Evidence with a **Human check** checklist: the manual checks from `docs/agents/verification.md` that this diff touches, then every `unverified` criterion. The PR is ready to merge when the human has ticked each box.

Screenshots and videos appear only when the user asked for them. `gh` cannot upload images into a PR body, so name the local file paths and tell the user to drag them into the PR.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.
