# Upstream

Most skills in `skills/engineering/` come from
[mattpocock/skills](https://github.com/mattpocock/skills). The first commit
of this repo holds the unmodified upstream files. The second commit holds
the local changes on top of them.

| Skill | Upstream path | Forked from commit |
| --- | --- | --- |
| code-review | `skills/engineering/agent-code-review` | `12634f63ac25e60a32869116a6e3c06032cf1e17` |
| grill-with-docs | `skills/engineering/agent-grill-with-docs` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| implement | `skills/engineering/agent-implement` | `adadb05629fd2a12717e1db6b4aa698116b6c3c9` |
| pr | `skills/engineering/agent-pr` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| retro | `skills/engineering/agent-retro` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| setup-matt-pocock-skills | `skills/engineering/agent-setup` | `8755a4c96542ff9da36645553da16948ca9f77f1` |
| tdd | `skills/engineering/agent-tdd` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |
| triage | `skills/engineering/agent-triage` | `e946a268133cd39384f3cc0394d8c0ea90ae1b70` |

## Bundled dependencies

These copies come from the local installation of Matt Pocock's skills. The folder hashes are from its installer lockfile. Each bundled copy uses an `agent-` name.

| Bundled skill | Upstream source path | Installed folder hash |
| --- | --- | --- |
| `agent-grilling` | `skills/productivity/grilling/SKILL.md` | `f551b6e0d219fdda0b6abf277f8f915b3127d1e9` |
| `agent-domain-modeling` | `skills/engineering/domain-modeling/SKILL.md` | `ea30ee454ba264543dbe40737973b1a5afb9f0e6` |
| `agent-codebase-design` | `skills/engineering/codebase-design/SKILL.md` | `4cbe1c131e1ea54109cb1e4e5f3c505810db6606` |
| `agent-writing-for-agents` | `skills/productivity/writing-for-agents/SKILL.md` | `ad2925850efb8973a72d2e666f7a975f9a2d4a9b` |
| `agent-to-spec` | `skills/engineering/to-spec/SKILL.md` | `136b9651747cfccbfbb7c50a6b0dfb757e7547d2` |
| `agent-to-tickets` | `skills/engineering/to-tickets/SKILL.md` | `2dee20ad722a31c04ededf9f2d83842473573045` |

## Pulling in upstream changes

To see what upstream changed in a skill since the fork:

```sh
git clone https://github.com/mattpocock/skills.git /tmp/mattpocock-skills
git -C /tmp/mattpocock-skills diff <forked-from-commit> HEAD -- skills/engineering/<skill>
```

Apply the parts you want by hand, then update the commit in the table above.
