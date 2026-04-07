---
title: "Automated Market Makers"
tags: [defi, ethereum]
confidence: agent-researched
related: [ethereum-execution-model, mev, smart-contracts-overview]
prereqs: [ethereum-execution-model]
week: 7
---

# Automated Market Makers

## Core Idea
An Automated Market Maker (AMM) replaces traditional order books with liquidity pools and a deterministic pricing formula. Anyone can trade against the pool at any time, and anyone can deposit assets to become a liquidity provider. The price is set algorithmically based on the ratio of assets in the pool.

## How It Works
The dominant AMM design uses the **constant product formula**: `x × y = k`, where `x` and `y` are the reserves of two tokens and `k` is a constant that must be preserved after every trade. This is the model used by Uniswap V2 and most AMM forks.

When a trader buys token Y with token X, they add X to the pool and remove Y. The amounts are calculated so that `k` stays the same. The [[smart-contracts-overview]] governing the pool enforce this invariant automatically — no counterparty needed, no matching engine.

**Liquidity Providers (LPs)** deposit equal dollar value of both tokens and receive LP tokens representing their share of the pool. Every trade charges a fee (e.g., 0.3% on Uniswap V2), which accumulates in the pool and is distributed proportionally to LPs on withdrawal. LPs take on **impermanent loss** — if the price ratio shifts significantly from when they deposited, they would have been better off just holding the tokens.

### Price Slippage
Because price is a function of the reserve ratio, every trade moves the price. A large trade shifts the ratio dramatically, meaning the last units of the trade are bought at a much worse price than the first. This is price slippage. The deeper the pool (more liquidity), the less any single trade moves the ratio and the less slippage a trader experiences. Thin pools are especially vulnerable — a whale-sized trade can push the effective price far above the quoted spot price. Traders set a **slippage tolerance** (e.g., 0.5%) and the [[ethereum-execution-model]] will revert the transaction if the actual fill exceeds it.

### Arbitrage
AMM prices are purely a function of pool reserves — they do not update automatically when external market prices move. When the AMM price for a token diverges from the price on a centralized exchange (or another AMM), arbitrageurs exploit the gap: buy the underpriced token on one venue, sell on the other, pocket the difference. This activity continuously brings AMM prices back in line with broader market prices. Arbitrage is the mechanism by which AMMs stay accurate, but it comes at the cost of LPs, who effectively sell the appreciating token at a stale price until an arb trade corrects it. [[MEV]] bots compete aggressively for these arbitrage opportunities, often within the same block.

## Key Takeaways
- AMMs price assets via a formula over pool reserves, not via matched buy/sell orders.
- The constant product formula `x × y = k` ensures liquidity is always available at some price.
- LPs earn fees but bear impermanent loss when prices move.
- Large trades suffer more slippage; deeper pools reduce slippage.
- Arbitrageurs keep AMM prices aligned with external markets but extract value from LPs in doing so.

## Common Misconceptions
- **"AMMs always give a fair price."** They give a mathematically consistent price, but it can be far from the market rate for large trades or thin pools.
- **"Being an LP is risk-free passive income."** Fee revenue must outweigh impermanent loss, which is not guaranteed in volatile markets.
