---
title: "Blockchain Trilemma"
tags: [scaling]
confidence: agent-researched
related: [scaling-overview, optimistic-rollups, zk-rollups, proof-of-work]
prereqs: []
week: 10
---

# Blockchain Trilemma

## Core Idea
The blockchain trilemma is the claim that a blockchain system can only optimize for two of three properties at once: decentralization, security, and scalability. Vitalik Buterin popularized this framing to explain why every major design choice involves a fundamental trade-off. Bitcoin and Ethereum both deliberately prioritize decentralization and security at the expense of scalability.

## How It Works
Each property pulls against the others. Decentralization means a large number of independent validators with commodity hardware can participate — no central authority controls the network. Security means the chain is resistant to 51% attacks, double spends, and malicious validators. Scalability means the network can process high transaction throughput with low latency.

Bitcoin achieves roughly 7 transactions per second (tps) and Ethereum roughly 15 tps at the base layer. Visa handles around 24,000 tps at peak. The gap is not incidental — it is structural. Increasing throughput at L1 typically means larger blocks, faster block times, or reduced validator requirements, each of which erodes decentralization or security.

The [[proof-of-work]] consensus mechanism illustrates the trade-off directly: its computational difficulty creates strong security guarantees and makes it easy for anyone with a full node to verify the chain, but it caps throughput to protect those properties. Attempts to simply raise the block size (as in the [[bitcoin-block-structure]] debates) risk saturating broadcast links and pricing out smaller validators, concentrating the network.

Layer 2 systems like [[optimistic-rollups]] and [[zk-rollups]] attempt to break or sidestep the trilemma by moving execution off-chain while inheriting L1 security. The [[scaling-overview]] topic covers the architectural split between L1 and L2 in detail.

## Example
Bitcoin block size is capped at roughly 1 MB (with SegWit extending this to ~4 MB weight). This keeps full node requirements low enough for individuals to run on standard hardware, preserving decentralization. The cost is that at 10-minute block intervals and ~2,000–4,000 transactions per block, throughput stays in the single-digit tps range.

## Key Takeaways
- The trilemma frames decentralization, security, and scalability as mutually exclusive in pairs — you can optimize two, but the third suffers.
- Bitcoin and Ethereum chose decentralization + security; their low tps figures are a feature of that choice, not a bug to be patched at L1.
- L2 solutions (rollups, payment channels) are the primary strategy for escaping the trilemma without sacrificing L1 guarantees.
- Chains with very high tps (Solana, early BSC) typically achieve it by reducing validator counts or hardware requirements — trading decentralization.

## Common Misconceptions
The trilemma is a heuristic, not a proven theorem. Some argue that specific cryptographic techniques (ZK proofs, sharding) genuinely break it rather than shift the cost. The debate is active; the trilemma is best understood as a useful design lens, not an absolute law.
