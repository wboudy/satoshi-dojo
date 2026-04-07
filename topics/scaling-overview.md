---
title: "Scaling Overview"
tags: [scaling]
confidence: agent-researched
related: [blockchain-trilemma, optimistic-rollups, zk-rollups, bitcoin-block-structure]
prereqs: [blockchain-trilemma]
week: 10
---

# Scaling Overview

## Core Idea
Blockchain scaling strategies divide into two layers: L1 (the base chain itself) and L2 (systems built on top of L1 that inherit its security). Simply making L1 blocks bigger does not solve scaling in a sustainable way because it raises hardware requirements for validators and shrinks the set of participants who can run a full node. L2 approaches move execution off-chain while settling finality on L1.

## How It Works
**Why bigger blocks fail.** The [[bitcoin-block-structure]] debate made this concrete: doubling block size roughly doubles the bandwidth and storage requirements for every full node. At sufficient scale, only data-center operators can afford to participate, collapsing decentralization. Faster block times compound the problem — if blocks arrive faster than they propagate, forks proliferate and security degrades. The [[blockchain-trilemma]] formalizes this: gains in throughput come at the cost of decentralization or security.

**Payment channels.** The simplest L2 primitive is a payment channel. Two parties lock funds into a multisig UTXO on-chain (the channel open), then exchange signed balance updates off-chain as many times as they want. Neither party needs to broadcast intermediate states to the network — only the final settlement transaction hits L1 when the channel closes. The Lightning Network generalizes this into a routed network of channels, allowing payments between parties who don't share a direct channel by routing through intermediaries. Off-chain transactions are entirely invisible to the rest of the network; they carry no broadcast cost and don't consume block space.

**Rollups.** [[optimistic-rollups]] and [[zk-rollups]] extend the principle to arbitrary smart contract execution. Both batch many transactions off-chain and post compressed data back to L1. The distinction is in how correctness is enforced: optimistic rollups assume validity and allow fraud challenges; ZK rollups post a cryptographic validity proof. In both cases, the L1 chain provides data availability and dispute resolution without executing every transaction itself.

**Block size limits and the debate.** Bitcoin's 1 MB block limit (later extended via SegWit to ~4 MB weight) was a deliberate choice to keep full node operation accessible. The block size wars of 2015–2017 ended with a community split (Bitcoin Cash forking off) and the conclusion that L2 — not bigger blocks — is the preferred scaling path for networks that value decentralization.

## Example
Alice and Bob open a Lightning channel by each depositing 0.01 BTC into a 2-of-2 multisig. They then send each other micropayments (coffee, streaming sats, etc.) by exchanging updated commitment transactions off-chain. After 10,000 exchanges, they close the channel with a single on-chain transaction. The L1 blockchain processed two transactions total regardless of how many payments occurred.

## Key Takeaways
- L1 is the base settlement layer; L2 inherits L1 security while executing off-chain.
- Larger blocks raise node requirements and erode decentralization — not a free lunch.
- Payment channels (Lightning) let two parties transact unlimited times with only two on-chain transactions.
- Off-chain transactions are private to the parties involved and impose no burden on the broader network.
- Rollups are the dominant L2 paradigm for general-purpose computation on Ethereum.
