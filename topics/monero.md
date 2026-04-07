---
title: "Monero"
tags: [privacy]
confidence: agent-researched
related: [privacy-fundamentals, tornado-cash, digital-signatures]
prereqs: [privacy-fundamentals, digital-signatures]
week: 6
---

# Monero

## Core Idea
Monero is a privacy-focused cryptocurrency that makes privacy mandatory for all transactions. Rather than ZK-SNARKs, it achieves anonymity through ring signatures (sender hiding), stealth addresses (receiver hiding), and RingCT (amount hiding). Every Monero transaction is private by default — there is no transparent mode.

## How It Works
**Ring signatures** (sender hiding): When Alice sends Monero, she does not sign the transaction alone. Instead, she selects a set of other outputs from the blockchain as "decoys" and produces a ring signature — a cryptographic signature that proves *someone* in the group of N outputs authorized the spend, without revealing which one. A verifier can confirm the signature is valid (one of the N members signed) but cannot determine who. This is formalized using linkable ring signatures (LSAG/MLSAG): "linkable" means if you sign two transactions with the same key, a special tag (the key image) reveals the double-spend — analogous to [[tornado-cash]]'s nullifier mechanism.

The key image is a deterministic function of the private key: I = x · H_p(P), where x is the private key and H_p is a hash-to-curve function. If Alice spends the same output twice, both key images are identical, and the network rejects the second.

See [[digital-signatures]] for ring signature foundations.

**Stealth addresses** (receiver hiding): Alice does not publish her actual address. Instead, she publishes a public key pair. For each payment, the sender generates a one-time address that only Alice can detect and spend, using a Diffie-Hellman key exchange. An observer sees a payment to a one-time address but cannot link it to Alice's published address or to other payments Alice received. Alice scans the blockchain with her private view key to find incoming payments.

**RingCT** (amount hiding): Transaction amounts are hidden using Pedersen commitments — a homomorphic commitment scheme that allows the network to verify that inputs equal outputs (no inflation) without learning the actual amounts. See related ideas in [[commitment-schemes]]-style constructions.

**Contrast with Zcash**: Zcash uses ZK-SNARKs (see [[tornado-cash]] for similar ZK mechanics) and has an optional shielded pool — privacy is opt-in. Monero's privacy is mandatory. This gives Monero a larger practical anonymity set because all transactions are mixed together, but Zcash's ZK approach provides stronger formal cryptographic guarantees per transaction. Monero's ring signature approach relies on larger rings and probabilistic privacy rather than cryptographic zero-knowledge.

**Real-world usage**: The Lazarus Group (North Korean state-sponsored hackers) has used Monero to launder stolen cryptocurrency, in part because chain analysis firms report significantly lower de-anonymization success rates against Monero compared to Bitcoin. This is cited as evidence that Monero's privacy is operationally effective — and as a reason regulators push exchanges to delist it.

See [[privacy-fundamentals]] for anonymity set analysis and why mandatory privacy matters for set size.

## Example
Alice sends 1 XMR to Bob. The transaction shows: a ring of 16 outputs (15 decoys + Alice's real one), a one-time stealth address for Bob, a Pedersen commitment hiding the amount, and a key image that will invalidate any future attempt to re-spend Alice's output. No chain analyst can determine which of the 16 inputs was real, who Bob is, or how much was sent.

## Key Takeaways
- Ring signatures hide the sender among a decoy set; larger rings increase privacy
- Stealth addresses ensure receiver privacy — each payment goes to a unique one-time address
- RingCT hides amounts using homomorphic commitments while preserving balance validity
- Key images prevent double-spending without revealing which output was spent
- Mandatory privacy gives Monero a larger default anonymity set than Zcash's opt-in shielding
- Used by Lazarus Group for laundering — demonstrates real-world effectiveness and regulatory concern

## Common Misconceptions
Monero is not perfectly anonymous — research has shown that with ring sizes of 4 or fewer (prior to protocol upgrades), a significant fraction of real inputs could be identified statistically. Current default ring size is 16, which substantially raises the difficulty. Additionally, the transaction graph of stealth addresses is still public; only the linkage to real identities is hidden.
