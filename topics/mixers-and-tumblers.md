---
title: "Mixers and Tumblers"
tags: [privacy, bitcoin]
confidence: agent-researched
related: [privacy-fundamentals, chain-analysis, tornado-cash]
prereqs: [privacy-fundamentals]
week: 6
---

# Mixers and Tumblers

## Core Idea
Mixers and tumblers attempt to break the transaction graph link between a sender and a receiver. The goal is to sever the traceability that [[chain-analysis]] exploits — after using a mixer, it should be computationally or probabilistically infeasible to link a deposit address to a withdrawal address.

## How It Works
**CoinJoin**: Multiple independent users cooperate to combine their inputs and outputs into a single transaction. Because a transaction with N inputs paying N outputs of equal size creates N! possible input-to-output mappings, an observer cannot determine which input funded which output. The users must coordinate (e.g., through a server like Wasabi Wallet's coordinator) to construct the joint transaction, but no participant needs to trust the coordinator with their funds — they only sign the final transaction after verifying their own output is included.

Key requirement: outputs must be equal denomination. If inputs are 0.5 BTC, 1 BTC, and 2 BTC and outputs vary in size, amount correlation immediately re-links them.

**Mixnets**: Route transaction information or the coins themselves through multiple intermediary nodes. Each node knows only its predecessor and successor, not the full path. This is analogous to onion routing (Tor). Applied to Bitcoin, a mixnet might route a coin through three custodial hops before delivery.

**Centralized tumblers**: A trusted third party accepts coins and returns different coins of equivalent value (minus a fee). Bitcoin Fog operated this way. The limitation is obvious: the operator sees all inputs and outputs and can de-anonymize users, cooperate with law enforcement, or simply steal funds.

**Limitations of all mixing approaches**:
- **Timing analysis**: if you deposit at 3:00 PM and withdraw at 3:01 PM, the temporal correlation narrows the anonymity set
- **Amount correlation**: non-equal amounts leak information even across hops
- **Denial of service**: a malicious participant in CoinJoin can refuse to sign, requiring multiple rounds
- **Graph-level attacks**: if the anonymity set is small (few participants in the mix), privacy gains are limited

See [[tornado-cash]] for a ZK-proof-based approach that solves some of these limitations by using cryptographic guarantees rather than coordination among users. See [[privacy-fundamentals]] for anonymity set analysis.

## Example
Alice and Bob each want to pay Carol and Dave 1 BTC respectively. Instead of Alice→Carol and Bob→Dave (two traceable transactions), they construct a CoinJoin: one transaction with inputs [Alice's 1 BTC, Bob's 1 BTC] and outputs [Carol's address 1 BTC, Dave's address 1 BTC]. A chain analyst sees two inputs and two outputs of equal size — both input-output mappings are equally plausible.

## Key Takeaways
- Mixers sever the transaction graph link between sender and receiver
- CoinJoin is non-custodial: users never give up control of funds
- Equal denomination outputs are required to prevent amount-correlation de-anonymization
- Centralized mixers require trusting the operator and are a single point of legal/operational failure
- Timing and amount analysis can still compromise mixing if not carefully managed

## Common Misconceptions
CoinJoin does not hide that mixing occurred — a chain analyst can detect a CoinJoin transaction by its equal-output structure. It hides *which* input paid *which* output, but the mixing event itself is visible on-chain.
