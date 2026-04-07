---
title: "51% Attack"
tags: [consensus, security, bitcoin]
confidence: agent-researched
related: [proof-of-work, selfish-mining, bitcoin-transactions, fork-resolution]
prereqs: [proof-of-work]
week: 4
---

# 51% Attack

## Core Idea
A 51% attack occurs when a single miner or coordinated group controls more than half of a network's total hash power. With this majority, the attacker can build a private chain faster than the honest network, enabling double-spends, transaction censorship, and chain reorganizations. The attack does not break cryptographic primitives — it exploits the probabilistic nature of [[proof-of-work]] consensus.

## How It Works
Bitcoin's security rests on the assumption that no single entity controls a majority of hash power. The [[fork-resolution]] rule says the heaviest chain (most cumulative proof-of-work) wins. If an attacker controls >50% of hash power, their private chain grows faster than the honest chain in expectation, allowing them to eventually overtake it.

The canonical double-spend attack works as follows:
1. Attacker broadcasts a transaction paying merchant, receives goods.
2. Simultaneously, attacker mines a private chain where those coins are spent back to themselves.
3. Once the merchant considers the payment confirmed (e.g., 6 blocks deep), the attacker releases their private chain, which has now accumulated more work than the public chain.
4. Honest nodes switch to the heavier chain. The original payment transaction is now orphaned — it never happened as far as the network is concerned.

**Probability analysis**: The attacker's chance of successfully catching up from k blocks behind decreases exponentially with k. Nakamoto's original paper derived this formally: with attacker hash fraction q and honest fraction p = 1-q, the probability the attacker catches up from z blocks behind is:

`P(catch up) ≈ (q/p)^z` for q < p

At q = 0.3 (30% attacker), catching up 6 blocks has probability ~0.1%. At q = 0.5, catching up is guaranteed given enough time. This is why [[bitcoin-transactions]] are commonly considered "confirmed" after 6 blocks — the probability of reversal is negligibly small for all realistic attacker fractions below 50%.

**What an attacker can do:**
- Double-spend by reversing their own transactions
- Censor specific transactions by refusing to include them
- Block reward theft is not possible — the attacker cannot create coins from nothing or steal others' coins cryptographically

**What an attacker cannot do:**
- Change the block reward
- Create coins without valid proof-of-work
- Spend coins they do not have the private keys for

**Game theory** explains why Bitcoin has never suffered a 51% attack despite its dominance. The hardware and electricity cost of acquiring >50% of Bitcoin's hash power runs into the billions of dollars. The most profitable use of that hash power is honest mining — earning legitimate block rewards. A successful double-spend attack would tank the Bitcoin price, destroying the value of the attacker's hardware investment. For Bitcoin-scale networks, attack costs exceed realistic gains. Smaller chains with lower total hash power — like some altcoins — have been successfully attacked multiple times (Ethereum Classic suffered multiple 51% attacks in 2020).

[[selfish-mining]] is often confused with 51% attacks but is distinct: selfish mining is profitable below 50% and earns disproportionate rewards; a 51% attack requires majority control and enables transaction reversal.

## Example
Imagine a footrace where the longest distance covered determines who wins. You are at mile 5 when your opponent (with 60% of total running speed) is secretly at mile 6. Even though they are only 1 mile ahead, because they run faster, they will always extend their lead. Eventually they lap you. Their hidden race counts as the official result, and your miles are erased.

## Key Takeaways
- >50% hash power allows building a privately longer chain, enabling double-spends
- Probability of successful reversal decreases exponentially with block depth — 6 confirmations is standard
- Attacker can double-spend and censor transactions but cannot steal arbitrary coins or inflate supply
- Bitcoin is economically resistant: attack cost exceeds realistic profit due to price impact and hardware costs
- Smaller PoW chains have significantly lower attack costs and have been successfully attacked

## Common Misconceptions
A 51% attacker cannot spend other people's coins. The cryptographic ownership model (private keys) is unaffected — the attack only controls which valid transactions get confirmed, not the underlying ownership of funds.
