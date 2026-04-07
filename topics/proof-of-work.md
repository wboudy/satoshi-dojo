---
title: "Proof of Work"
tags: [consensus, bitcoin]
confidence: agent-researched
related: [hash-functions, sybil-attacks, selfish-mining, 51-percent-attack, bitcoin-economics]
prereqs: [hash-functions, distributed-consensus]
week: 3
---

# Proof of Work

## Core Idea
Proof of Work is a consensus mechanism that requires participants to expend computational effort — specifically, to find a nonce such that the hash of a block header falls below a target value. Valid solutions are trivially verifiable by anyone but require brute-force search to produce. This asymmetry between verification cost and production cost is the foundation of Bitcoin's security model.

## How It Works
A miner's job is to find a nonce such that `H(block_header || nonce) < T`, where H is SHA-256 (applied twice in Bitcoin), and T is the current difficulty target. Because [[hash-functions]] behave as random oracles — meaning the output is computationally indistinguishable from a random number — there is no shortcut. Each nonce produces an unpredictable output, and the only strategy is to try values sequentially or in parallel until one works.

The **memoryless property** is crucial: previous hash attempts carry no information forward. Whether you have tried 1 million nonces or zero, your probability of success on the next attempt is identical. This makes the mining lottery fair — a miner with 10% of global hash power wins each block race with roughly 10% probability, regardless of how long they have been trying. It also means mining hardware cannot be "warmed up" or given a head start.

**Difficulty adjustment** keeps the system calibrated. Every 2016 blocks (approximately two weeks), Bitcoin nodes independently calculate how long those 2016 blocks took to mine. If the elapsed time was less than two weeks, the target T is decreased (harder puzzle); if more, T is increased (easier puzzle). The goal is a steady ~10-minute average block interval. This self-regulating mechanism means that as more miners join and total hash power rises, the network automatically compensates by making the puzzle harder. Difficulty adjustment is computed deterministically from the blockchain itself — no central authority needed.

The nonce field in a block header is 32 bits, giving about 4 billion possible values. Modern mining hardware exhausts the entire nonce space in seconds, so miners also vary the extra nonce field in the coinbase transaction (which changes the merkle root) to effectively expand the search space to an astronomical range.

Understanding PoW is prerequisite to understanding both [[selfish-mining]] (which exploits block timing to gain disproportionate rewards) and [[51-percent-attack]] (which exploits majority hash power to rewrite history). The same memoryless property that makes mining fair also means that a miner who controls more hash power wins a proportionally larger share of blocks in expectation.

## Example
Imagine rolling a pair of dice and trying to get a total below 3. You need to roll snake eyes (1+1=2). On average, you will roll 18 times before succeeding. Each roll is independent — your 17 failed rolls do not make you more likely to succeed on roll 18. That is the memoryless property. Now imagine the game master wants rolls to average every 10 minutes globally. If more players join and the collective rolling rate doubles, the game master changes the target to "roll below 2" (only 1+1), making it twice as hard. That is difficulty adjustment.

## Key Takeaways
- Mining requires finding a nonce where H(block_header || nonce) < target T
- SHA-256 behaves as a random oracle — no shortcut exists, only brute force
- Memoryless property: each hash attempt is independent of all previous attempts
- Difficulty adjusts every 2016 blocks to maintain ~10 minute block times
- PoW is Bitcoin's solution to Sybil resistance: you cannot fake computational work

## Common Misconceptions
The target T is not a fixed number — it changes every 2016 blocks. "Mining difficulty" refers to how small T is; a lower T means fewer valid hashes exist, so more attempts are required on average.
