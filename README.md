# Fletcher

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/fletcher?style=flat&logo=github)](https://github.com/nirholas/fletcher/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/fletcher?style=flat)](https://github.com/nirholas/fletcher/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/fletcher/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/fletcher/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->


Fletcher is a set of Solidity contracts for Robinhood Chain, with a TypeScript SDK, a web interface and a keeper, that splits one tokenized stock into two dated ERC-20s: FLOOR, which has the first claim on the share up to a split point, and TURBO, which takes everything above it. The two together are always exactly the share, so there is nothing to liquidate.

**Status:** not deployed to mainnet, no external audit, and the source is proprietary (all rights reserved, see [License](#license)). Foundry, Solidity 0.8.26, 92 contract tests.

Deposit one tokenized share. The contract mints two ERC-20s against it:

- **FLOOR** takes the first claim on the share, up to a split point, plus the dividend accrual.
- **TURBO** takes everything above the split point, and nothing below it. Roughly 20x leverage at mint.

The two together are always exactly the share, so the vault is fully collateralised at every
possible settlement price. There is no liquidation engine, no margin call, no protocol balance
sheet and no bad debt. Merge both halves back into the stock, free, any time before settlement.

```
mint    R stock in         →  R FLOOR + R TURBO out
merge   R FLOOR + R TURBO  →  R stock out            free, any time before settlement
settle  once, at maturity, against the official close print
redeem  each leg claims its share of the same vault
```

---

## Why this shape

**0DTE is Robinhood's volume engine, and turbos are the instrument that survives outside the US.**
ESMA killed binaries and capped CFDs; knock-out certificates remain securities and are already a
large retail product in Germany, the Netherlands and the Nordics. This is that instrument, dated
daily, on chain.

**The structure has forty years of precedent.** Canadian split-share corporations do exactly this:
one underlying, a preferred share taking a capped first claim and a capital share taking the
residual. Fletcher is that, with a public split point and a free merge.

**Two retail cohorts underwrite each other.** FLOOR is a fixed-term savings buyer. TURBO is a
leverage buyer. Neither is quoted a rate by the protocol: the funding rate is whatever discount
FLOOR trades at, set by the two books clearing against each other. Nothing is published, nothing is
governed.

**Liquidity concentrates instead of fragmenting.** Each series is a single ERC-20 per leg, so a
name's leverage demand lands in two tradeable tokens rather than spreading across an option grid of
dozens of shallow strikes.

No options venue is live on Robinhood Chain. Fletcher is the first dated, leveraged instrument on
the chain that settles against the real equity rather than against a pool.

---

## Why there is no liquidation engine

At settlement with close `P` and split point `K`, the vault's raw stock `R` divides as:

```
floorStock = R * min(P, K) / P
turboStock = R - floorStock
```

Those sum to `R` for every `P > 0`: `P` far above `K`, `P` collapsing toward zero, `P` exactly at
`K`. TURBO's leverage comes from the split point sitting just under the share price, not from
borrowing, so there is nothing to margin call.

That matters more on this chain than on most. While a tokenized equity is halted its `transfer`
reverts outright, so a protocol that *needed* to seize collateral could not do it at any incentive,
at any price. Fletcher never needs to. This is the same halt problem
[Sherwood](https://github.com/nirholas/sherwood) and [TECHDOLLAR](https://github.com/nirholas/techdollar)
are built around, answered by removing the seizure rather than pricing it.

---

## Why it never settles against a pool

On 30 August a launchpad-created AMC pair traded **35x above the real equity** across a weekend,
with the equity market shut and no arbitrageur able to close it. That price was real, on chain, and
completely wrong. A protocol that settled against it would have handed TURBO the entire vault on a
print that never existed.

A series settles on an **official close carried by a quorum of signed reporter quotes**, and refuses
to settle at all unless the session is closed and the quote is usable. The pool is where the legs
trade. It is never what they settle against.

Fletcher consumes [Sherwood's oracle](https://github.com/nirholas/sherwood) rather than shipping a
second one: a second oracle with a second reporter set is a second thing to get wrong.
`SherwoodSettlementSource` freezes that live quote into a dated, write-once close per trading day.

---

## Corporate actions, and the one genuinely hard problem

A tokenized equity carries dividends and splits in a single ERC-8056 number, `uiMultiplier()`. Those
two events need **opposite** treatment, and telling them apart is the hardest thing in this
protocol:

| Event | Shape | What happens to the split point | Why |
|---|---|---|---|
| **Distribution** | a rise of a few basis points | nothing | FLOOR's claim is `multiplier × min(price, strike)`, so leaving the strike alone is exactly what hands the accrual to FLOOR |
| **Split** | a clean ratio, 20%+ from 1 | divided by the ratio | a 2:1 on a $170 strike would otherwise leave FLOOR claiming `2 × min($85, $170)`, the whole vault, and zero TURBO |
| **Anything else** | neither shape | series freezes | see below |

This is not theoretical. NVDA's live multiplier on 4663 read exactly `1e18` on 7 September 2026 and
`1.000775159164630595e18` on 10 September: a 7.75 basis point distribution, effective
`2026-09-10T00:00:30Z`. `contracts/test/fork/LiveChain.t.sol` asserts that real accrual classifies as
a dividend against the live chain.

**The third outcome is a first-class answer, not a failure.** A change that is neither a small rise
nor a clean ratio freezes the series into merge-only. Nobody is liquidated, nobody is settled at a
strike nobody can defend, and every holder can still recombine the two halves and walk out with the
stock. A classifier that guesses wrong moves real money between two cohorts, so anything ambiguous
refuses.

---

## Launch it like a launchpad, not a desk

Series creation is permissionless: pick a ticker, a split point and a maturity, deposit, one
transaction. `FletcherLaunchpad` goes further and leaves two live markets behind:

- Both legs are seeded into **Uniswap v4 pools quoted in the underlying**, so a FLOOR at 0.94 NVDA
  and a TURBO at 0.06 NVDA visibly add to one NVDA. Any deviation is an arbitrage that ends in a
  `merge()`.
- **Liquidity is locked for the life of the series.** `collectFees` runs `modifyLiquidity` at zero,
  which returns fees and cannot touch principal, and the only other call site that passes a delta is
  `withdrawPrincipal`, which reverts until 30 days past maturity.
- **The launcher earns the swap fees on both legs.** Anyone may call `collectFees`, which pays the recorded launcher, and the fees still in the position come out with the principal at withdrawal. Seeding a real book is the profitable
  move, and listing a strike nobody trades wastes the launcher's own stock. The market picks which
  split points survive.

Three things bound it, all checked on chain:

- **Depth qualification.** A name must hold in-range Uniswap v3 liquidity across three observations
  spanning eight hours. In-range rather than a balance, because a balance can be raised by a plain
  transfer; sustained rather than instantaneous, because anything read in the calling block can be
  arranged in the calling block with a flash position.
- **Opening price bounds.** The seeded price is checked against the settlement source, so a book
  cannot open 35x away from the instrument it splits.
- **A leverage ceiling.** The split point may sit at most 98% of spot, which caps TURBO at 50x.

And the lock has an end: `withdrawPrincipal` returns the launcher's position 30 days after maturity.
Locking forever is right for a perpetual token and wrong for a dated one, where liquidity left in
the pool after settlement is principal destroyed on a book nobody will trade again.

---

## What is in the box

| Package | What |
|---|---|
| [`contracts`](contracts) | Foundry. `Series`, `FletcherFactory`, `MultiplierAccountant`, `DepthGate`, `FletcherLaunchpad`, `SherwoodSettlementSource`. No owner, no upgrade path, no pause. 92 tests including fuzz invariants, a launchpad suite against Uniswap's real `PoolManager`, regressions for every finding of the September review, and 11 fork tests against live chain 4663. |
| [`packages/sdk`](packages/sdk) | `@fletcher/sdk`. Address book, the series arithmetic reimplemented in TypeScript, and a client that batches a series' reads into one multicall. 47 tests, 17 of them asserting parity against a fixture generated by the contracts themselves. |
| [`apps/web`](apps/web) | The interface. A payoff chart that explains the instrument in a glance, a series table, and a launch form that derives the split point from a target leverage. 16 tests. |
| [`apps/keeper`](apps/keeper) | Records official closes and settles matured series. A liveness convenience, not a trusted party. 6 tests. |

---

## Quick start

```bash
git submodule update --init --recursive   # contracts/lib: forge-std, solady, v4-core, solmate
pnpm install
pnpm test                              # everything: 161 tests across contracts, SDK, web and keeper
pnpm dev                               # the interface, on :5273
```

Or a piece at a time:

```bash
forge test --root contracts            # 81 tests, fork tests skip without an endpoint
pnpm --filter @fletcher/sdk test       # 47 tests, 17 parity cases against the contracts
pnpm check:docs                        # links resolve, and quoted test counts are real
```

Fork tests need an archive endpoint. The official RPC and publicnode answer current reads but
reject historical state, which makes them unusable as a fork source:

```bash
RHC_RPC_URL=https://rpc-robinhood.blockmachine.io forge test --root contracts --match-path 'test/fork/*'
```

---

## Using the SDK

```ts
import { FletcherClient, parseUsd, strikeForLeverage, formatLeverage, WAD } from "@fletcher/sdk";

// Pick a leverage, not a strike. Nobody thinks in strikes.
const spot = parseUsd("178.50");
const strike = strikeForLeverage(spot, 20n * WAD);   // 169.57

const fletcher = new FletcherClient(addresses);
const series = await fletcher.getSeries("0x...");
const { floorValueX8, turboValueX8, leverage } = fletcher.quote(series, spot);

console.log(formatLeverage(leverage));               // "20.0x"
```

Full reference: [`docs/sdk.md`](docs/sdk.md).

---

## Deploying

```bash
SHERWOOD_ORACLE=0x... forge script script/Deploy.s.sol \
  --root contracts --rpc-url $RHC_RPC_URL --broadcast
```

Nothing is owned, upgradeable or pausable, so there is no admin step after it and no key to hold.
The Uniswap and USDG addresses default to the verified Robinhood Chain deployments.

**Fletcher is not deployed to mainnet.** Neither is Sherwood, whose oracle it settles against. The
contracts are complete and tested; the remaining step is a deployed oracle to point at.

---

## Documentation

- [`docs/protocol.md`](docs/protocol.md) the instrument, the arithmetic, and every invariant
- [`docs/corporate-actions.md`](docs/corporate-actions.md) how dividends and splits are told apart
- [`docs/settlement.md`](docs/settlement.md) where the close comes from and why it is never a pool
- [`docs/launchpad.md`](docs/launchpad.md) permissionless series creation and locked liquidity
- [`docs/sdk.md`](docs/sdk.md) the TypeScript reference
- [`docs/security.md`](docs/security.md) the trust model, what can go wrong, and what cannot
- [`docs/addresses.md`](docs/addresses.md) every Robinhood Chain address, and how it was verified

---

## Related work

Fletcher is the fourth protocol in a series built on Robinhood Chain's tokenized equities:

- [Loxley](https://github.com/nirholas/loxley) the x402 payment rail
- [Quiver](https://github.com/nirholas/quiver) intent-based swap aggregation
- [Sherwood](https://github.com/nirholas/sherwood) halt-aware lending, and the oracle Fletcher settles against
- [TECHDOLLAR](https://github.com/nirholas/techdollar) a CDP against tokenized equities

## FAQ

### What is Fletcher?

A protocol for Robinhood Chain that takes one tokenized equity and issues two ERC-20s against it for a chosen maturity: FLOOR and TURBO. FLOOR is paid first, up to the split point (the strike). TURBO is paid everything above it. Series creation is permissionless.

### Why is there no liquidation?

At settlement with close `P` and split point `K`, FLOOR is owed `min(P, K) / P` of each unit of stock and TURBO the rest, so the two always add up to exactly the stock in the vault. TURBO's leverage comes from the split point sitting just under the share price, not from borrowing. The contracts hold no owner, no upgrade path and no pause switch.

### Can I get my stock back before maturity?

Yes. `merge` burns equal amounts of FLOOR and TURBO and returns the stock, with no fee, for as long as the series has not settled. After settlement each leg is redeemed separately with `redeem`.

### What is the settlement price, and who settles?

An official close, taken from Sherwood's reporter-quorum oracle through `SherwoodSettlementSource`, which freezes it into one write-once close per trading day. Nothing settles against a pool price. `settle()` can be called by anyone once the series has matured and that close exists. The keeper app only automates the call.

### What happens on a dividend or a split?

A small rise in the stock's `uiMultiplier` is read as a distribution and leaves the split point alone, which hands the accrual to FLOOR. A clean ratio of 20% or more is read as a split and divides the split point by the ratio. Anything else freezes the series into merge-only, so holders can still recombine the two legs and take the stock.

### What if the stock is halted?

Minting and merging both move the stock, so they revert while its `transfer` is paused. `settle()` is deliberately not gated on a halt because it moves no stock, but `redeem` will revert until transfers resume.

### What limits does a series have?

At most 90 days to maturity, and a split point between 10% and 98% of the reference price, which caps TURBO at 50x leverage. `FletcherFactory.createSeries` also requires the equity to pass the `DepthGate` check on its Uniswap v3 liquidity.

### Is it deployed, audited or open source?

None of the three. It is not deployed to mainnet (the oracle it settles against is not deployed either), `docs/security.md` records that there has been no external audit, and the licence is proprietary with all rights reserved.

### How do I run the tests?

`git submodule update --init --recursive`, then `forge test --root contracts` (81 tests pass, 11 fork tests skip without `RHC_RPC_URL`) or `pnpm test` for the contracts, SDK, web and keeper together.

## License

All rights reserved. Copyright (c) 2026 nirholas. This is proprietary source: reading it here
grants no license to use, copy, modify, or distribute it. See [`LICENSE`](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/fletcher&type=Date)](https://www.star-history.com/#nirholas/fletcher&Date)

<!-- three.ws:growth -->
## Support the project

If fletcher saves you time, **[star it on GitHub](https://github.com/nirholas/fletcher)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=fletcher%3A%20Turbos%20and%20floors%20for%20tokenized%20stocks%20on%20Robinhood%20Chain&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffletcher) · [Share on Bluesky](https://bsky.app/intent/compose?text=fletcher%3A%20Turbos%20and%20floors%20for%20tokenized%20stocks%20on%20Robinhood%20Chain%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ffletcher) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffletcher) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffletcher&t=fletcher%3A%20Turbos%20and%20floors%20for%20tokenized%20stocks%20on%20Robinhood%20Chain) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffletcher&title=fletcher%3A%20Turbos%20and%20floors%20for%20tokenized%20stocks%20on%20Robinhood%20Chain)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/fletcher` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/fletcher/issues) or [start a discussion](https://github.com/nirholas/fletcher/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/fletcher)](https://github.com/nirholas/fletcher/graphs/contributors)

<!-- /three.ws:growth -->
