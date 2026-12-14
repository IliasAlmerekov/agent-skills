---
name: agent-setup
description: "Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, domain doc layout, and verification doc. Run once before first use of the other engineering skills."
disable-model-invocation: true
---

# Set up Agent skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for the three category roles and five state roles of `agent-triage`
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **Verification**: where the tests live, how an agent starts and drives the app, the property-testing library, and the checks a human makes, so `agent-implement` can prove each change

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. If a legacy file exists, offer to `git mv` it to its `GLOSSARY` name and rewrite those names in `docs/agents/domain.md`.
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: does this skill's prior output already exist?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- The tracker's existing labels (`gh label list` / `glab label list`): labels that already name a triage role under another string
- Is the `agent-triage` skill installed? (a `agent-triage` skill folder alongside this one, or `agent-triage` in your available skills.) This decides whether Section B runs at all.
- How the app runs: `docker-compose.yml`/`compose.yaml`, `.ddev/`, `Makefile` targets, `package.json` `dev`/`start` scripts, `composer.json` scripts. Also whether commands run through a prefix (`ddev exec`, `docker compose exec <service>`), where the tests live (`tests/`, `__tests__`, `*.spec.ts`, `phpunit.xml`), the test commands, and any property-testing library already installed (fast-check, Eris, Hypothesis).
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.

### 2. Settle the open answers

Reuse values already configured in `docs/agents/` and the existing `Agent skills` block. Use Sections A to D to fill missing values. If an existing value conflicts with the repo or another config file, propose that change explicitly and preserve the existing value until the user approves. Then summarise what's present and what's missing, and ask the user, in one message, only what exploration left open:

- the tracker, when no `git remote` points at GitHub or GitLab;
- label overrides, when the tracker already holds labels that name a triage role under another string;
- the domain layout, when exploration found monorepo signals;
- the verification facts no file reveals: the test login, setup steps, the manual checks before merge, and the Drive when the app's interface leaves it open.

Lead each question with the recommended answer so the user can accept it in a word. With nothing open, go straight to step 3.

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. `agent-triage`, `agent-to-tickets` and `agent-implement` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip this section entirely if the `agent-triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

The defaults are the eight roles of `agent-triage`, each label string equal to its name: the categories `bug`, `enhancement`, `debt`, and the states `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Ask about a role only when the tracker already holds a label that names it under another string (e.g. `bug:triage` for `needs-triage`, `type: bug` for `bug`); record the override so `agent-triage` applies the existing label instead of creating a duplicate.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found monorepo signals.

**Section D: Verification.** Always runs. Propose the Exec prefix from `.ddev/` or the compose file (`none` when commands run on the host). Propose the Autofix, Lint and Typecheck commands from the repo's scripts and config (`package.json` or `composer.json` scripts, a `Makefile`, the CI workflow). Propose the test locations and commands, and for a runnable app the start, URL, and log commands, from what exploration found. Propose the **Drive** from the app's interface: `playwright` for a browser UI, `http` for an API, `cli` for a command-line tool, `tmux` for a TUI, `simulator <command>` for a device with one, `manual` when only a human can operate it. A library with no app has no Run block. Done when every field of [verification.md](./verification.md) holds a value from exploration or from the user's answers in step 2.

### 3. Confirm and edit

Show the user the proposed additions and edits to:

- The `## Agent skills` block for `AGENTS.md`, and the `@AGENTS.md` line for `CLAUDE.md` (see step 4)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md` (only when `agent-triage` is installed), and `docs/agents/verification.md`

Let them edit before writing. If the files, pointers, and labels already match, report that setup is complete and stop.

### 4. Write

**Pick the file to edit.** The block goes in `AGENTS.md`, which every agent reads; Claude Code reads it through an import. Create `AGENTS.md` when it is missing. Then make sure `CLAUDE.md` holds the line `@AGENTS.md`: add the line to an existing `CLAUDE.md`, or create `CLAUDE.md` with that line alone. When an existing `CLAUDE.md` already carries an `## Agent skills` block, move the block to `AGENTS.md`.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### Verification

[one-line summary: exec prefix, lint command, test command, how the app is driven]. See `docs/agents/verification.md`.
```

Include the `### Triage labels` sub-block, and write `docs/agents/triage-labels.md`, only when `agent-triage` is installed. When it isn't, both are omitted.

When `agent-triage` is installed on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

Update only the approved fields in existing docs. Create missing docs from these seed templates:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `agent-triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout
- [verification.md](./verification.md): lint and autofix commands, tests, how to run and drive the app, manual checks

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` directly later; re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.
