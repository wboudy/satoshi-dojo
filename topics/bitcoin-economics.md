---
title: "Bitcoin Economics"
tags: [bitcoin, economics]
confidence: agent-researched
related: [proof-of-work, bitcoin-block-structure, bitcoin-transactions]
prereqs: [proof-of-work]
week: 4
---

# Bitcoin Economics

## Core Idea
Bitcoin's monetary policy is encoded in the protocol and enforced by every full node. The supply is capped at 21 million BTC, issued on a predictable schedule through block rewards that halve every 210,000 blocks. As the block subsidy declines, transaction fees are designed to take over as the primary miner incentive.

## How It Works
The **block reward** began at 50 BTC when Satoshi mined the genesis block in January 2009. Every 210,000 blocks — roughly four years at a 10-minute average block time — the subsidy is cut in half. This halving schedule produces a geometric series: 50 + 25 + 12.5 + 6.25 + ... BTC per block. Summing the geometric series gives a total supply that converges to exactly **21 million BTC** (in practice ~20,999,999.97 BTC due to integer rounding in the protocol).

Fixed-point precision matters here. Bitcoin amounts are stored as integers in units of **satoshis** (1 satoshi = 10^-8 BTC). There is no floating-point arithmetic in the protocol — all amounts, including the subsidy, are computed in satoshis to avoid rounding ambiguity. The block subsidy halves in satoshis; once it reaches 0 satoshis (around the year 2140), no new bitcoin will ever be created.

Miners earn income from two sources: the block subsidy and **transaction fees** collected from every [[bitcoin-transactions]] included in a block. Fees are implicit (the difference between input and output values) and are entirely voluntary, but miners rationally prioritize higher-fee transactions. As the subsidy diminishes, the fee market must grow to sustain miner revenue and therefore maintain the [[proof-of-work]] security budget.

The halving schedule creates a **deflationary** issuance curve by design. Unlike fiat currencies where a central bank can expand supply arbitrarily, Bitcoin's supply path is fixed and public. Every participant can compute the exact subsidy for any future block. This predictability is central to Bitcoin's value proposition as "digital gold" — scarcity is enforced by the [[bitcoin-block-structure]] consensus rules, not by an institution.

Block size limits constrain transaction throughput, creating fee pressure during high-demand periods. This is not a bug — it is the mechanism through which miners will eventually earn sufficient fees to replace the subsidy.

## Example
Think of the halving like a gold mine that yields 50 oz per day in year one, 25 oz per day in year five, 12.5 oz per day in year nine, and so on. The total gold ever mined converges to a fixed ceiling no matter how long mining continues. The mine does not close — it keeps producing, but in ever-smaller amounts, and the miners stay because buyers pay a premium to have their gold transactions processed.

## Key Takeaways
- The block reward started at 50 BTC and halves every 210,000 blocks (~4 years).
- Total supply converges to ~21 million BTC via a geometric series.
- All amounts are integers in satoshis (10^-8 BTC) — no floating-point in the protocol.
- Miner revenue = block subsidy + transaction fees; fees become dominant as subsidy shrinks.
- The supply schedule is enforced by consensus rules and cannot be changed unilaterally.

## Common Misconceptions
- "The last bitcoin will be mined in 2140, then mining stops" — mining continues indefinitely; only the subsidy reaches zero. Miners continue earning transaction fees.
- "Halvings predictably double the price" — the halving is public knowledge and may be priced in ahead of time; past price behavior does not guarantee future results.
