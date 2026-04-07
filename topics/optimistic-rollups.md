---
title: "Optimistic Rollups"
tags: [scaling, ethereum]
confidence: agent-researched
related: [scaling-overview, zk-rollups, blockchain-trilemma, ethereum-execution-model]
prereqs: [scaling-overview, ethereum-execution-model]
week: 10
---

# Optimistic Rollups

## Core Idea
Optimistic rollups execute transactions off-chain in batches and post the resulting transaction data to L1, but do not post a proof of correctness. Instead, they assume ("optimistically") that all submitted executions are valid. Anyone who believes a batch is fraudulent has a window of time to submit a fraud proof, which triggers on-chain re-execution to verify and — if fraud is confirmed — revert the bad state.

## How It Works
A sequencer collects user transactions and executes them off-chain. It then posts two things to L1: a state root (a commitment to the new state after execution) and the full transaction data. Posting the full data is the data availability requirement — without it, nobody could reconstruct the off-chain state or generate a fraud proof. This is why data availability is not optional; it is the security foundation of the whole system.

During the **challenge window** (approximately 7 days on Optimism and Arbitrum), any observer can replay the posted transaction data locally using their own copy of the [[ethereum-execution-model]], compare the result to the posted state root, and submit a fraud proof if they find a discrepancy. The fraud proof causes the L1 contract to re-execute the disputed step on-chain. If the challenger is correct, the fraudulent state root is reverted and the sequencer loses a bond.

The 7-day window is the main UX cost: withdrawals from an optimistic rollup to L1 are delayed by the challenge period. Liquidity bridges can front the funds immediately (for a fee), but the underlying security mechanism still requires the full window.

The [[scaling-overview]] article explains how this differs from payment channels and why posting data to L1 is what lets rollups support arbitrary smart contracts rather than fixed payment logic. Compare with [[zk-rollups]], which replace the challenge window with an immediately verifiable proof.

**OP Stack and the Superchain.** Optimism's OP Stack is an open framework for deploying optimistic rollup chains that share sequencing infrastructure and bridge contracts. Chains built on OP Stack (Base, Zora, Mode, and others) form the "Superchain" — a network of interoperable L2s that can eventually pass messages and assets between each other trustlessly.

## Example
Practice midterm T/F Q8 tested this directly: "Optimistic rollups must post all transaction data to L1 for anyone to be able to verify execution." **True.** If only state roots were posted, no third party could reconstruct the execution trace needed to generate a fraud proof, breaking the security model entirely.

## Key Takeaways
- Transactions execute off-chain; only data and state roots are posted to L1.
- "Optimistic" means validity is assumed by default — fraud proofs are the fallback.
- The challenge window (~7 days) delays L1 withdrawals but is essential to the security model.
- Full transaction data must be posted to L1 (data availability requirement) — this is the key exam point.
- Optimism and Arbitrum are the dominant implementations; OP Stack enables the Superchain ecosystem.

## Common Misconceptions
Fraud proofs are not submitted automatically — they require an active, honest watcher to detect and challenge bad state roots. The security of an optimistic rollup depends on the assumption that at least one honest party is monitoring the chain during each challenge window.
