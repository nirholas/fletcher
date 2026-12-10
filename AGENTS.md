# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Fletcher splits one tokenized stock on Robinhood Chain into two dated ERC-20s, FLOOR and TURBO, that always add up to the stock, so there is no liquidation engine. It is a pnpm workspace with Foundry contracts, a TypeScript SDK, a web app and a keeper.

- Source: https://github.com/nirholas/fletcher
- Primary languages: Solidity and TypeScript
- License: proprietary, all rights reserved (see the LICENSE file). `package.json` says `UNLICENSED`. Do not change the licence.
- Status: not deployed, no external audit (`docs/security.md`).

## Repository layout

- `contracts/`: Foundry project (solc 0.8.26, EVM cancun, via_ir off). `src/Series.sol` (mint, merge, settle, redeem), `FletcherFactory.sol`, `MultiplierAccountant.sol` (dividend versus split), `DepthGate.sol`, `FletcherLaunchpad.sol`, `adapters/SherwoodSettlementSource.sol`. Tests in `test/`, fork tests in `test/fork/`.
- `packages/sdk/`: `@fletcher/sdk`. `packages/sdk/test/fixtures.json` is written by `contracts/test/Fixtures.t.sol`, so regenerate it with `forge test --root contracts` rather than editing it.
- `apps/web/`: Vite and TypeScript interface. `apps/keeper/`: records closes and settles matured series.
- `plugins/fletcher-sdk/` and `.claude-plugin/`: the Claude Code plugin.
- `docs/`: protocol, corporate actions, settlement, launchpad, SDK, security, addresses.
- `scripts/check-docs.mjs`: checks links and the test counts quoted in the docs.

## Setup

```bash
git submodule update --init --recursive   # contracts/lib: forge-std, solady, v4-core, solmate
pnpm install
```

## Commands

| Task | Command |
|---|---|
| contract tests | `forge test --root contracts` (81 pass, 11 fork tests skip without `RHC_RPC_URL`) |
| everything | `pnpm test` (contracts, SDK, web, keeper, docs check) |
| docs check | `pnpm check:docs` |
| build | `pnpm run build` |
| web app | `pnpm dev` (port 5273) |

Run the tests before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Rules

- There is no owner, upgrade path or pause switch in the contracts. Do not add one.
- A series settles only against the official close from the settlement source, never a pool price.
- When you change a test count, update the numbers in `README.md` and `scripts/check-docs.mjs`.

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
