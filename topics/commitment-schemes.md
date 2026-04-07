---
title: "Commitment Schemes"
tags: [cryptography]
confidence: agent-researched
related: [hash-functions, tornado-cash, mev]
prereqs: [hash-functions]
week: 2
---

# Commitment Schemes

## Core Idea
A commitment scheme lets a party "lock in" a value without revealing it, and later "open" the commitment to prove what the value was. Think of sealing a number in an envelope: the envelope hides the number (hiding), but you cannot swap the number for a different one after sealing (binding). Commitment schemes are foundational for privacy-preserving protocols, fair coin flips, and MEV mitigation in blockchain contexts.

## How It Works

**The Two Properties.**

1. **Hiding.** The commitment `c = Commit(v, r)` reveals nothing about `v` to a computationally bounded observer. Formally: for all PPT adversaries and all pairs of values `v_0, v_1`, the distributions `{Commit(v_0, r)}` and `{Commit(v_1, r)}` are computationally indistinguishable. The randomness `r` (called a *blinding factor* or *salt*) is essential — without it, a deterministic commitment to a small value space (e.g., "yes/no") is trivially broken by exhaustive hashing.

2. **Binding.** It is computationally infeasible to find two openings for the same commitment: no PPT adversary can find `(v, r)` and `(v', r')` with `v ≠ v'` such that `Commit(v, r) = Commit(v', r')`. This is the guarantee that a committer cannot change their mind after committing.

These two properties are in tension: a perfectly hiding commitment (information-theoretically) cannot be perfectly binding (and vice versa). In practice, hash-based commitments achieve computational hiding and computational binding simultaneously.

**Hash-Based Commitments.** The simplest construction:

```
Commit(v, r) = H(v || r)
```

where `r` is a uniformly random blinding factor (typically 256 bits) and `||` is concatenation. To open, reveal `(v, r)`; the verifier checks `H(v || r) == c`.

- *Hiding* follows from the preimage resistance of [[hash-functions]]: given `H(v || r)` with random `r`, finding `v` requires inverting `H` or guessing `r`.
- *Binding* follows from collision resistance: finding `(v', r')` such that `H(v' || r') = H(v || r)` requires a hash collision.

The blinding factor `r` is critical. Without it, `Commit(v) = H(v)` is not hiding for small value spaces — anyone can enumerate all possible `v` and hash each one. Tornado Cash uses this principle: each deposit commits to `H(nullifier || secret)` where both `nullifier` and `secret` are 31-byte random values, making brute force completely infeasible.

**The Commit-Reveal Pattern.** The protocol has two phases:

1. **Commit phase**: The committer broadcasts `c = H(v || r)`. This is public and immutable.
2. **Reveal phase**: The committer broadcasts `(v, r)`. Anyone can verify `H(v || r) == c`.

The binding property ensures the committer cannot equivocate between phases (cannot produce a different valid `(v', r')`). The hiding property ensures observers learn nothing about `v` during the commit phase.

**Applications in Blockchain.**

*Tornado Cash deposits*: When depositing ETH, the user computes `commitment = keccak256(nullifier || secret)` and submits it to the contract. The contract adds it to a Merkle tree of deposits (see [[merkle-trees]]). To withdraw, the user proves they know a `(nullifier, secret)` pair that opens a commitment in the tree, without revealing *which* commitment — using a zero-knowledge proof. The commitment scheme is what hides the link between deposit and withdrawal.

*MEV mitigation — commit-reveal for transactions*: In [[mev]]-sensitive contexts (e.g., auctions, AMM trades), users can first broadcast an encrypted or hashed commitment to their transaction, then reveal it in the next block. This prevents front-runners from seeing the transaction content before it is included. The binding property ensures the user cannot switch to a different transaction after seeing block conditions.

*Identity commitments (HW2)*: In the homework, you committed to your name by computing `keccak256(abi.encodePacked(name))`. Here `r = ""` (no blinding factor) — acceptable because names are not secret, only unique. The commitment is binding: you cannot later claim a different name maps to the same hash.

## Key Takeaways
- Hiding: the commitment reveals nothing about the value before opening.
- Binding: you cannot change the value after committing.
- Hash-based commitment: `c = H(v || r)` with random `r` gives computational hiding and binding.
- The blinding factor `r` is mandatory for hiding when the value space is small.
- Tornado Cash, MEV-resistant auctions, and identity systems all rely on this primitive.

## Common Misconceptions
- "H(v) is a commitment." Without a blinding factor, it is only binding, not hiding — any observer can hash all likely values to find `v`.
- "Revealing the commitment reveals the value." No — revealing the *commitment* `c` reveals nothing. Revealing the *opening* `(v, r)` reveals the value.
- "Perfect hiding and perfect binding can coexist." They cannot simultaneously — at least one must be computational rather than information-theoretic.
