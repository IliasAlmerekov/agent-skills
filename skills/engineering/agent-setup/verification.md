# Verification

How an agent proves a change in this repo. `agent-implement` reads this file to pick and run the proof for each acceptance criterion; `agent-pr` reads the manual checks.

## Checks

Commands that hold the code to the house style. `agent-implement` runs Autofix, then Lint, on the changed files before every commit.

- **Exec**: `<prefix every command in this file runs through, e.g. ddev exec, docker compose exec app, or "none">`
- **Autofix**: `<command that rewrites fixable lint and format findings, e.g. npx eslint --fix && npx prettier --write, or "none">`
- **Lint**: `<command that reports lint findings, e.g. npx eslint>`
- **Typecheck**: `<command, or "none">`

## Tests

- **Location**: `<where tests live, e.g. tests/Unit, src/**/*.spec.ts>`
- **Single file**: `<command that runs one test file>`
- **Full suite**: `<command the repo runs before merge>`
- **Property testing**: `<library, e.g. fast-check, Eris, Hypothesis, or "none installed">`

## Run

Omit this block for a library with no app.

- **Start**: `<command that brings the app up, e.g. docker compose up -d>`
- **Ready when**: `<command or URL that answers once the app is up>`
- **Drive**: `<playwright | http | cli | tmux | simulator <command> | manual>`
- **URL or entry point**: `<base URL, binary, or device address>`
- **Test login**: `<non-production test account, or "none">`
- **Setup**: `<seed data, cache clears, or "none">`
- **Logs**: `<command that tails the app logs>`
- **Stop**: `<command that brings the app down>`

## Manual checks

What a human confirms before merge, and when each applies.

- `<check, e.g. "print a receipt on the real terminal: after any change to receipt layout">`
