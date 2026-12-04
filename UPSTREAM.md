# Upstream

Every skill in `skills/engineering/` is a modified copy of a skill from
[mattpocock/skills](https://github.com/mattpocock/skills). The first commit
of this repo holds the unmodified upstream files. The second commit holds
the local changes on top of them.

| Skill | Upstream path | Forked from commit |
| --- | --- | --- |
| code-review | `skills/engineering/code-review` | `12634f63ac25e60a32869116a6e3c06032cf1e17` |
| grill-with-docs | `skills/engineering/grill-with-docs` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| implement | `skills/engineering/implement` | `adadb05629fd2a12717e1db6b4aa698116b6c3c9` |
| pr | `skills/engineering/pr` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| retro | `skills/engineering/retro` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| setup-matt-pocock-skills | `skills/engineering/setup-matt-pocock-skills` | `8755a4c96542ff9da36645553da16948ca9f77f1` |
| tdd | `skills/engineering/tdd` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| triage | `skills/engineering/triage` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |

## Pulling in upstream changes

To see what upstream changed in a skill since the fork:

```sh
git clone https://github.com/mattpocock/skills.git /tmp/mattpocock-skills
git -C /tmp/mattpocock-skills diff <forked-from-commit> HEAD -- skills/engineering/<skill>
```

Apply the parts you want by hand, then update the commit in the table above.
