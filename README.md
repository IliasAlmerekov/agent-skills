![A conveyor carries a ticket through triage, clarification, build and test, and review to a pull request.](assets/pipeline.png)

# Agent skills

Skills for coding agents like Codex and Claude Code. They help you turn a ticket into a reviewed pull request.

## Install

```sh
npx skills add mattpocock/skills -g -s grilling domain-modeling codebase-design writing-for-agents to-tickets
npx skills add IliasAlmerekov/agent-skills -g
```

Run `/setup-matt-pocock-skills` once per repo. Start with `/triage`. Use `/lplan` or `/grill-with-docs` if decisions are open. Run `/implement`, then `/code-review` in a fresh session. Use `/pr` to write the pull request and `/retro` after merging.

[Upstream sources](UPSTREAM.md) · [Lucas Meijer's skills](https://github.com/lucasmeijer/lucas-skills) · [Ponytail](https://github.com/DietrichGebert/ponytail) · [PR credits](skills/engineering/pr/CREDITS.md) · [MIT license](LICENSE)
