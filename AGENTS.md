# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Turbos and floors for tokenized stocks on Robinhood Chain

- Source: https://github.com/nirholas/fletcher
- Primary language: Solidity
- License: Other (see the LICENSE file)

## Repository layout

- `apps/`
- `contracts/`
- `docs/`
- `packages/`
- `scripts/`
- `README.md`
- `LICENSE`
- `package.json`

## Setup

```bash
git submodule update --init --recursive   # Solidity dependencies in contracts/lib
pnpm install
```

## Commands

| Task | Command |
|---|---|
| dev | `pnpm run dev` |
| build | `pnpm run build` |
| test | `pnpm test` |
| lint | `pnpm run lint` |

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/fletcher/issues
- Questions and ideas: https://github.com/nirholas/fletcher/discussions
- Security issues: report privately at https://github.com/nirholas/fletcher/security/advisories/new, never in a public issue.
