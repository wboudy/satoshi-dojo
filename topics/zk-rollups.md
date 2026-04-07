---
title: "ZK Rollups"
tags: [scaling, ethereum, zero-knowledge]
confidence: agent-researched
related: [scaling-overview, optimistic-rollups, zk-snarks-vs-starks, zk-proof-fundamentals, blockchain-trilemma]
prereqs: [scaling-overview, zk-proof-fundamentals]
week: 10
---

# ZK Rollups

## Core Idea
ZK rollups execute transactions off-chain and post a cryptographic validity proof (a ZK proof) to L1 alongside compressed transaction data. Unlike [[optimistic-rollups]], correctness is proven mathematically before the state root is accepted — there is no challenge window because no challenge is needed. If the proof verifies, the execution was correct by the guarantees of the proof system.

## How It Works
A prover collects transactions, executes them off-chain, and generates a ZK proof (either a SNARK or a STARK — see [[zk-snarks-vs-starks]]) that attests: "given this prior state root and these transactions, the resulting state root is correct." The L1 verifier contract checks the proof. Verification is cheap and fast on-chain even though proof generation is computationally expensive off-chain. Once the proof verifies, the new state root is final immediately — no waiting period.

This gives ZK rollups **faster finality** than optimistic rollups. Withdrawals to L1 can be processed as soon as the proof is verified (minutes to hours depending on proving time), rather than waiting 7 days for a challenge window to expire.

The trade-off is on the prover side. Generating a ZK proof over a large batch of transactions requires substantial computation — specialized hardware (GPUs or FPGAs) and significant time. This makes ZK rollups more expensive to operate and historically harder to make EVM-compatible, since the EVM's instruction set is not naturally amenable to ZK circuit construction.

The relationship to the [[blockchain-trilemma]] is instructive: ZK rollups represent one of the more credible arguments that the trilemma can be genuinely relaxed rather than just shifted. By proving execution validity cryptographically, they achieve scalability without sacrificing the security guarantees of the base layer. The [[scaling-overview]] covers the broader L1/L2 architecture that makes this possible.

**Implementations.** zkSync Era uses SNARKs and its own compiler to achieve EVM compatibility. Starknet uses STARKs (post-quantum resistant, no trusted setup) and its own Cairo VM rather than the EVM. Scroll and Polygon zkEVM both target bytecode-level EVM equivalence. Polygon began as a PoS sidechain but has reoriented its L2 strategy around ZK technology; Polygon zkEVM aims to be fully EVM-compatible with ZK proofs securing every batch.

## Example
A user on zkSync submits a token swap. The sequencer batches it with thousands of other transactions, generates a SNARK proving the entire batch executed correctly, and posts the proof and compressed calldata to Ethereum mainnet. The L1 verifier contract checks the proof in a single transaction. The user's withdrawal to L1 is available within hours, not days.

## Key Takeaways
- ZK rollups post a validity proof to L1; correctness is mathematically guaranteed, not assumed.
- No challenge window means faster finality for users compared to optimistic rollups.
- Proof generation is computationally expensive — the main operational trade-off.
- SNARKs (zkSync, Polygon zkEVM, Scroll) vs STARKs (Starknet) differ in trusted setup requirements and proof size.
- ZK rollups are arguably the strongest current candidate for breaking the blockchain trilemma.

## Common Misconceptions
"ZK" in ZK rollup refers to the proof system used (zero-knowledge proofs), but most ZK rollups do not actually hide transaction data — they post calldata publicly for data availability. The "zero-knowledge" property used here is really the succinctness and verifiability of the proof, not privacy. True privacy-preserving ZK rollups are a separate (and more complex) design space.
