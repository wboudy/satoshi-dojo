---
title: "Nullifiers"
tags: [privacy, cryptography]
confidence: agent-researched
related: [tornado-cash, commitment-schemes, zk-proof-fundamentals]
prereqs: [commitment-schemes]
week: 9
---

# Nullifiers

## Core Idea
A nullifier is a unique value derived deterministically from a secret, revealed at spending time to prevent double-spending in privacy-preserving systems. Because the spending action in a private system does not reveal which commitment is being consumed, the protocol needs another mechanism to ensure the same coin cannot be spent twice — that is the nullifier's job.

## How It Works
In a system like [[tornado-cash]] or Zcash, a user's secret encodes two things: proof of ownership and a unique spending tag. The nullifier is derived from the secret in such a way that:

1. **Deterministic**: the same secret always produces the same nullifier. If Alice tries to spend the same deposit twice, she will produce the same nullifier both times.
2. **Non-linking**: the nullifier does not reveal which commitment it corresponds to. An observer sees the nullifier was spent but cannot correlate it to any specific entry in the commitment list.
3. **Unforgeable**: without knowing the secret, an attacker cannot produce the valid nullifier for someone else's commitment.

The contract or chain maintains a **nullifier set** — an append-only list of all nullifiers that have been revealed. Before processing a spend, the protocol checks: is this nullifier already in the set? If yes, reject. If no, add it and proceed.

In Tornado Cash specifically: Alice's secrets are sk1 and sk2. The commitment is h = H(sk1 || sk2) stored in the Merkle tree. The nullifier is derived from sk2. Alice's ZK proof (see [[zk-proof-fundamentals]]) proves she knows sk1 and sk2 consistent with some Merkle leaf, and also that the revealed nullifier is correctly derived from sk2. This ties the nullifier to the commitment without revealing which one.

In **Zcash**: notes have a secret spending key, and the nullifier is computed as a PRF (pseudorandom function) applied to that key and the note's position. The nullifier set is part of consensus — miners verify no duplicate nullifiers exist in the blockchain.

The nullifier pattern separates two concerns that are bundled in transparent systems:
- **Ownership proof** (I know the secret for this commitment) — done via ZK proof, stays private
- **Double-spend prevention** (this coin hasn't been spent) — done via nullifier, revealed publicly

See [[commitment-schemes]] for how the commitment h = H(sk1 || sk2) achieves hiding and binding properties that make this construction sound.

## Example
Alice deposits to Tornado Cash and receives commitment h = H(sk1 || sk2). She computes nullifier = H(sk2). On withdrawal, she reveals the nullifier and proves in ZK that she knows a valid (sk1, sk2) pair for some leaf. The contract checks its nullifier set: not present — proceed. Nullifier added. If Alice tries again with the same sk2, she produces the same nullifier. Contract checks: already in set — reject.

## Key Takeaways
- Nullifiers enable double-spend prevention in systems where the spending action must remain private
- The nullifier is deterministically derived from the secret: same deposit = same nullifier always
- The nullifier does not reveal which commitment is being spent
- The nullifier set is public and append-only; membership check is the double-spend check
- Used in Tornado Cash, Zcash, and other ZK-based privacy protocols

## Common Misconceptions
A nullifier is not a random value chosen at spend time — it must be deterministically derived from the secret. If it were random, a malicious user could generate a fresh nullifier each time and spend the same deposit repeatedly.
