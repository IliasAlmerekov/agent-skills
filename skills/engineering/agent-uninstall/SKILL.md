---
name: agent-uninstall
description: Uninstall the global Agent skills bundle.
disable-model-invocation: true
---

# Uninstall Agent skills

Run:

```sh
npx skills remove IliasAlmerekov/agent-skills -g -y
```

This targets the installer entries from `IliasAlmerekov/agent-skills`, including `agent-uninstall` itself. Report what the installer removed or any error it returned. If there are no matching entries, report that result and stop. Leave other skills and project configuration in place.
