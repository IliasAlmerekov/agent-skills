---
name: agent-uninstall
description: Uninstall the global Agent skills bundle.
disable-model-invocation: true
---

# Uninstall Agent skills

Run:

```sh
npx skills remove -g -y \
  agent-ci agent-code-review agent-codebase-design agent-domain-modeling \
  agent-grill-with-docs agent-grilling agent-implement \
  agent-lplan agent-pr agent-retro \
  agent-setup agent-tdd agent-to-spec agent-to-tickets \
  agent-triage agent-uninstall agent-writing-for-agents
```

Remove only the names shown above, including `agent-uninstall` itself. Preserve older skill names even when the installer records them under the same repository. Report what the installer removed or any error it returned. If there are no matching entries, report that result and stop. Leave other skills and project configuration in place.
