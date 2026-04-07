---
title: "Privacy Fundamentals"
tags: [privacy]
confidence: agent-researched
related: [chain-analysis, chaum-ecash, mixers-and-tumblers, tornado-cash]
prereqs: []
week: 6
---

# Privacy Fundamentals

## Core Idea
Pseudonymity means operating under a persistent identifier that is not directly tied to a real name — but all activity under that identifier is still linkable. Anonymity means actions cannot be attributed to any specific entity at all. Bitcoin addresses are pseudonymous, not anonymous: every transaction is recorded on a public ledger forever.

## How It Works
Bitcoin's design exposes every transaction to anyone with an internet connection. Once a single address is linked to a real identity — through a KYC exchange, a payment to a merchant, or leaked metadata — the entire history of that address and its transaction graph becomes attributable. This is why privacy on Bitcoin is considered **worse** than traditional banking: your bank can see your transactions, but the public cannot.

Two foundational privacy properties:

- **Unlinkability**: different interactions of the same user should not be linkable to each other. If Alice buys coffee and pays rent using Bitcoin, those two actions should not be traceable to the same person.
- **Anonymity sets**: your privacy is proportional to the number of users you are indistinguishable from. Larger anonymity set = harder to identify. A single user in a set of one has no privacy.

See [[chain-analysis]] for how these properties break down in practice, and [[mixers-and-tumblers]] for techniques that attempt to restore them.

Privacy-focused blockchains take different architectural approaches:
- **Zcash**: ZK-SNARK-based shielded transactions (see [[tornado-cash]] for a ZK mixer using similar ideas)
- **Monero**: ring signatures and stealth addresses, mandatory privacy
- **Aleo**: ZK-first, programmable private applications

The key insight from [[chaum-ecash]] is that strong privacy has been a goal since before Bitcoin existed — Chaum's 1982 work defined the properties we still use today.

## Example
Alice buys Bitcoin on Coinbase (KYC'd). She sends it to a wallet she thinks is private. She then sends from that wallet to pay for goods. The payment address is now linked to Coinbase, which is linked to Alice's government ID. Every downstream transaction is now attributable.

## Key Takeaways
- Bitcoin addresses are pseudonymous, not anonymous
- Unlinkability and large anonymity sets are the core goals of privacy systems
- Bitcoin's public ledger makes privacy worse than traditional banking without additional tooling
- Zcash, Monero, and Aleo represent three distinct approaches to on-chain privacy

## Common Misconceptions
Using a new address for every transaction does not provide anonymity — the transaction graph still connects inputs and outputs, and clustering heuristics can re-link addresses to a common owner.
