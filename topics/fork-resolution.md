---
title: "Fork Resolution"
tags: [consensus, bitcoin]
confidence: agent-researched
related: [proof-of-work, bitcoin-block-structure, 51-percent-attack, selfish-mining]
prereqs: [proof-of-work]
week: 3
---

# Fork Resolution

## Core Idea
A fork occurs when two miners solve the [[proof-of-work]] puzzle at nearly the same time and broadcast competing valid blocks to the network. The network temporarily splits — different nodes build on different tips. Fork resolution is the process by which this ambiguity collapses back into a single canonical chain, using the heaviest-chain rule to determine the winner.

## How It Works
Because Bitcoin's network has non-zero latency, two valid blocks can be discovered and propagated simultaneously. A node in Tokyo might receive block A first and start mining on top of it; a node in London receives block B first and mines on top of that. Both branches are valid — they each extend the previous block with a valid proof-of-work solution.

The resolution mechanism is the **heaviest chain rule**: nodes always build on the chain with the most cumulative proof-of-work, not strictly the longest by block count (though in practice they are nearly equivalent since each block has similar work). When one branch receives the next block first, that branch's cumulative work exceeds the competing branch. Nodes on the losing branch immediately switch their active chain tip to the heavier chain.

This is a subtle but important distinction: it is not "longest chain" but "most work." [[bitcoin-block-structure]] encodes each block's difficulty target, allowing nodes to calculate cumulative work precisely. A chain of 100 easy blocks could have less cumulative work than a chain of 99 harder blocks. The heaviest-chain rule is what Satoshi's whitepaper actually specifies.

**Orphaned blocks** are the casualty of fork resolution. The block on the losing branch becomes orphaned — it was valid when found but is no longer part of the canonical chain. The miner who found it receives no block reward (their coinbase transaction is now invalid). Transactions in the orphaned block are not lost permanently: they return to the **mempool** (the pool of unconfirmed transactions) and will likely be included in a future block on the winning chain. The exception is the coinbase transaction from the orphaned block — that simply disappears.

Natural forks from simultaneous discovery resolve quickly, typically within one or two block intervals (~10-20 minutes). This is because the next block found anywhere in the network almost always resolves the tie — both branches have equal work up to the fork point, so the first new block tips the balance.

**Deliberate forks** created by [[selfish-mining]] or [[51-percent-attack]] exploit these same mechanics. In selfish mining, the attacker uses their private chain as a tool to deliberately orphan honest miners' blocks. In a 51% attack, the attacker's superior hash power ensures their private chain eventually accumulates more work than the honest chain, forcing a reorganization.

Deep reorganizations (where many blocks are reversed) indicate an active attack. Shallow reorganizations of 1-2 blocks are normal network behavior under honest conditions and happen roughly once every few months on Bitcoin.

## Example
Two sprinters start a relay race from the same point at the same moment. Both run valid legs. At the exchange zone, one runner is half a step ahead. The team behind that runner takes the baton — the other runner's leg is "orphaned." Their effort was real and valid, but it doesn't count in the final race. The next exchange will happen on only one track, and the race continues unambiguously from there.

## Key Takeaways
- Simultaneous block discovery creates temporary forks that resolve within one to two block intervals
- The winner is the chain with the most cumulative proof-of-work, not strictly the most blocks
- Nodes switch to the heavier chain when it becomes available — this is deterministic and automatic
- Orphaned blocks' transactions return to the mempool and are re-confirmed in future blocks
- Deep reorganizations are evidence of attack; shallow 1-block orphans are normal network behavior

## Common Misconceptions
"Longest chain" is the common shorthand but the technically correct rule is "heaviest chain" (most cumulative work). In practice they are almost always the same, but the distinction matters when comparing chains mined at different difficulty levels.
