---
title: "Cryptographic Hash Functions"
tags: [cryptography]
confidence: agent-researched
related: [merkle-trees, hash-pointers, commitment-schemes, birthday-bound]
prereqs: []
week: 1
---

# Cryptographic Hash Functions

## Core Idea
A cryptographic hash function `H: {0,1}* → {0,1}^n` maps an arbitrary-length input to a fixed-length digest. It is the most basic primitive in blockchain cryptography — used to link blocks, commit to data, and build Merkle proofs. Unlike encryption, hashing is a one-way operation with no key and no inverse.

## How It Works

**The Three Security Properties.** Security is defined against a probabilistic polynomial-time (PPT) adversary — a computationally bounded attacker that runs in time polynomial in the security parameter `λ`.

1. **Preimage Resistance.** Given `h = H(x)`, it is computationally infeasible to find any `x'` such that `H(x') = h`. Formally: for all PPT adversaries `A`, `Pr[A(H(x)) = x' : H(x') = h] ≤ negl(λ)`. This is the "one-way" property; without it, you could reverse a commitment or recover a password from its stored hash.

2. **Second Preimage Resistance.** Given `x`, it is computationally infeasible to find `x' ≠ x` such that `H(x) = H(x')`. An attacker who has a specific input cannot find a colliding substitute. This protects data integrity — you cannot swap out a known message for a forged one with the same hash.

3. **Collision Resistance.** It is computationally infeasible to find *any* pair `(x, x')` with `x ≠ x'` and `H(x) = H(x')`. Formally: for all PPT adversaries `A`, `Pr[A() = (x, x') : x ≠ x', H(x) = H(x')] ≤ negl(λ)`. Collision resistance implies second preimage resistance (but not vice versa). This property is what lets [[merkle-trees]] inherit tamper-evidence from `H`.

**The Birthday Bound.** Collisions are unavoidable in principle (pigeonhole: infinitely many inputs map to `2^n` outputs). The question is how hard they are to find. A random search finds a collision with probability ≥ 1/2 after roughly `2^(n/2)` evaluations — this is the birthday bound, analogous to needing only ~23 people in a room for a >50% chance of a shared birthday. For SHA-256 (`n = 256`), the bound is `2^128` operations — currently infeasible. This is why 256-bit hashes are standard in blockchain; a 128-bit hash would only offer `2^64` collision resistance, which is marginal. The combinatorial argument follows from the coupon-collector / birthday-paradox analysis.

**The SHA-2 Family.** Bitcoin and Ethereum use SHA-256 (and Bitcoin uses double-SHA-256, `SHA256(SHA256(x))`, for extra margin). SHA-256 processes input in 512-bit blocks via a Merkle-Damgard construction: a compression function `f` is applied iteratively to a running state and each block, with length padding appended. The internal state is 256 bits; the output is the final state. SHA-512 uses 1024-bit blocks and a 512-bit state. Neither SHA-256 nor SHA-512 has known practical collision attacks (unlike SHA-1, which was broken in 2017).

Ethereum additionally uses Keccak-256 (part of the SHA-3 competition, though the standardized SHA3-256 uses slightly different padding). Keccak uses a sponge construction rather than Merkle-Damgard and is used for address derivation, storage slot keys, and the topic hashes in EVM logs.

**The Random Oracle Model (ROM).** In security proofs it is often convenient to model `H` as a *random oracle* — a truly random function that returns a fresh uniformly random output for each new input (and is consistent: same input always yields the same output). Real hash functions are not random oracles (they are deterministic circuits), but the ROM is a useful idealization. Many schemes proven secure in the ROM (like [[commitment-schemes]] and [[hash-pointers]]) are trusted in practice because no concrete attacks exploit the gap.

## Key Takeaways
- Preimage resistance: can't invert. Second preimage resistance: can't substitute. Collision resistance: can't find any pair.
- Collision resistance is strictly stronger than second preimage resistance.
- Birthday bound: collisions found in `~2^(n/2)` tries; this halves the effective security bits.
- SHA-256 (Bitcoin) and Keccak-256 (Ethereum) are the dominant hash functions in the blockchain ecosystem.
- The random oracle model treats `H` as a perfectly random function — useful for proofs, not literally true of real implementations.

## Common Misconceptions
- "SHA-256 is unbreakable forever." Security is computational, not absolute — sufficiently powerful quantum computers (running Grover's algorithm) would reduce preimage resistance to `2^(n/2)` and collision resistance to `2^(n/3)`, weakening SHA-256 noticeably.
- "Double-hashing doubles security." It adds a small margin against length-extension attacks but does not double the security bits.
