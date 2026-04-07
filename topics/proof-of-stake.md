---
title: "Proof of Stake"
tags: [consensus, ethereum]
confidence: agent-researched
related: [proof-of-work, distributed-consensus, ethereum-execution-model]
prereqs: [distributed-consensus]
week: 4
---

# Proof of Stake

## Core Idea
Proof of Stake replaces computational work with locked capital as the basis for Sybil resistance and validator selection. Participants deposit cryptocurrency as collateral, and the protocol selects them to propose or vote on blocks in proportion to their stake. Misbehavior is punished by destroying a portion of the deposited collateral — a mechanism called slashing.

## How It Works
In Ethereum's current PoS implementation, validators must deposit 32 ETH to participate. The protocol uses a randomness beacon to pseudo-randomly select one validator to **propose** a new block each slot (12 seconds), and a committee of validators to **attest** (vote on) the proposed block. A block is finalized when it accumulates attestations from a supermajority of stake-weighted validators across two consecutive epochs (~12.8 minutes each).

**Slashing** is the enforcement mechanism that makes misbehavior costly. If a validator signs two conflicting blocks for the same slot (equivocation), or votes in a way that contradicts a previously finalized checkpoint, the protocol destroys a portion of their 32 ETH stake and forcibly ejects them. This is the PoS equivalent of wasted electricity in [[proof-of-work]] — misbehaving is economically ruinous.

The **nothing-at-stake problem** is a classic theoretical concern. In PoW, mining on two competing forks simultaneously wastes real energy, so rational miners pick one chain. In naive PoS designs without slashing, validators have no reason not to vote on every fork — the "votes" cost nothing to produce. Ethereum's slashing rules directly address this: voting on conflicting chains is a slashable offense. A validator caught double-voting loses ETH, resolving the incentive problem.

The **Ethereum Merge** (September 15, 2022) replaced Ethereum's PoW engine with PoS, reducing the network's energy consumption by approximately 99.95%. The execution layer (transactions, smart contracts) remained intact; only the consensus layer changed. [[ethereum-execution-model]] was unaffected by the Merge.

Compared to [[proof-of-work]], PoS achieves similar Sybil resistance through economic capital rather than physical resources. The trade-offs are real: PoS validators can be identified (their stakes are public on-chain), which creates different censorship and regulatory risks than pseudonymous mining operations. [[distributed-consensus]] theorems still apply — Ethereum PoS is designed to tolerate up to 1/3 of stake being held by Byzantine validators, consistent with the 3f+1 requirement.

## Example
Think of PoS like a shareholder vote, where your voting power is proportional to the number of shares you own. To submit a fraudulent ballot, you would have to risk your own shares being destroyed upon discovery. The more shares you own, the more you can influence outcomes — but also the more you stand to lose if you cheat. A shareholder with 32% of shares cheating would destroy a third of their own wealth.

## Key Takeaways
- Validators lock ETH as collateral; selection probability is proportional to stake
- Slashing destroys collateral for provably malicious behavior (equivocation, surround votes)
- Nothing-at-stake problem is solved by slashing — voting on multiple forks is punishable
- The Ethereum Merge (Sept 2022) transitioned Ethereum from PoW to PoS, cutting energy use ~99.95%
- PoS tolerates up to 1/3 Byzantine stake, consistent with BFT 3f+1 requirement

## Common Misconceptions
PoS does not mean "richer validators are always selected." Selection is randomized — stake only determines the probability of selection. A validator with 0.1% of total stake will propose roughly 0.1% of blocks over time, not zero.
