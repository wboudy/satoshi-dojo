---
title: "Digital Signatures"
tags: [cryptography]
confidence: agent-researched
related: [crypto-math-foundations, public-key-cryptography, hash-functions, fiat-shamir-heuristic]
prereqs: [crypto-math-foundations]
week: 2
---

# Digital Signatures

## Core Idea
A digital signature scheme lets a party with a private key sign a message so that anyone with the corresponding public key can verify the signature — without the private key ever being shared. It provides authentication (this came from the key holder), integrity (the message was not altered), and non-repudiation (the signer cannot deny signing). Every Ethereum transaction carries an ECDSA signature; without it, the network cannot verify who authorized a state change.

## How It Works

**The Three Algorithms.** Every signature scheme is defined by:

1. `KeyGen(1^λ) → (sk, pk)`: Generates a secret key `sk` and public key `pk` from a security parameter.
2. `Sign(sk, m) → σ`: Produces a signature `σ` over message `m` using `sk`.
3. `Verify(pk, m, σ) → {0, 1}`: Outputs 1 (valid) if `σ` is a legitimate signature on `m` under `pk`.

**Security: UF-CMA.** The standard security notion is *Unforgeability under Chosen Message Attack* (UF-CMA). An adversary may request signatures on any messages of their choosing (the "chosen message" part). After this oracle access, the adversary must produce a valid signature on a *new* message — one not previously queried. Security means no PPT adversary wins this game with non-negligible probability. This models real-world attackers who may observe many valid signatures before attempting forgery.

**ECDSA (Bitcoin and Ethereum).** ECDSA is built on [[crypto-math-foundations|elliptic curve groups]]. Using secp256k1 with base point `G` of prime order `n`:

- `KeyGen`: Sample random `sk = d ∈ [1, n-1]`. Compute `pk = Q = d·G`.
- `Sign(d, m)`: Hash the message `e = H(m)`. Sample random nonce `k`. Compute `R = k·G`; let `r = R.x mod n`. Compute `s = k^{-1}(e + r·d) mod n`. Output `(r, s)`.
- `Verify(Q, m, (r,s))`: Compute `e = H(m)`, `u1 = e·s^{-1} mod n`, `u2 = r·s^{-1} mod n`. Check that `(u1·G + u2·Q).x mod n == r`.

Critical: the nonce `k` must be uniformly random and *never reused*. If two signatures share the same `k`, an observer can solve for `d`: `d = (s1·k - e1)/r mod n`. The PlayStation 3 private key was recovered in 2010 exactly this way.

**Schnorr Signatures (BIP-340).** Schnorr signatures have a simpler, provably secure construction and a key advantage: *linearity*.

- `Sign(d, m)`: Sample nonce `k`. Compute `R = k·G`. Compute challenge `e = H(R || pk || m)`. Compute `s = k + e·d mod n`. Output `(R, s)`.
- `Verify(pk, m, (R, s))`: Check `s·G == R + H(R || pk || m)·pk`.

Linearity enables **multisig aggregation**: multiple signers can produce a single signature indistinguishable from a single-signer signature by aggregating their public keys and nonces (MuSig protocol). This is why Bitcoin's Taproot upgrade (BIP-340/341) switched to Schnorr — it collapses `k-of-k` multisig to the same size as a single signature, saving block space and improving privacy.

**Lamport One-Time Signatures (Hash-Based).** Lamport signatures require only [[hash-functions]] — no elliptic curves, no number theory. They are quantum-resistant in principle and illustrate the power of hash functions alone.

Construction for signing a `k`-bit message hash:
- `KeyGen`: Generate `2k` random secret strings `x_{i,0}` and `x_{i,1}` for `i = 1..k`. The public key is their hashes: `y_{i,b} = H(x_{i,b})`.
- `Sign(m)`: Let `m_1...m_k` be the hash bits of `m`. For each bit `i`, reveal `x_{i, m_i}` (the string corresponding to that bit value).
- `Verify`: Check that `H(revealed_string_i) == y_{i, m_i}` for each bit.

**Why ONE-TIME is a hard constraint.** If you sign two messages `m` and `m'`:
- For every bit position where `m_i ≠ m'_i`, you've revealed both `x_{i,0}` and `x_{i,1}`.
- After seeing two signatures, an attacker knows both strings for all differing bit positions.
- After `log k` carefully chosen messages, the attacker accumulates all `2k` strings and can forge any message.
- Even signing just two messages leaks roughly half the secret key if the messages differ in half their bits.

Lamport signatures are a foundation for hash-based signature schemes like XMSS and SPHINCS+, which extend them to multi-use by organizing keys in a Merkle tree (see [[fiat-shamir-heuristic]] for the transform that generalizes such interactive constructions to non-interactive ones).

## Key Takeaways
- Three algorithms: KeyGen, Sign, Verify. Security goal: UF-CMA (forge on a new message despite chosen-message oracle access).
- ECDSA is widely deployed but fragile: nonce reuse is catastrophic, leaking the private key.
- Schnorr's linearity enables key aggregation and multisig compression — the rationale for BIP-340.
- Lamport signatures are hash-only and quantum-resistant but genuinely one-time: signing two messages leaks ~half the secret key; `log k` messages expose everything.
- All three schemes in [[public-key-cryptography]] rely on the hardness of inverting a one-way function (ECDLP or H).

## Common Misconceptions
- "Reusing a nonce just weakens security a little." It completely reveals the private key algebraically — there is no partial security.
- "Schnorr is newer and untested." Schnorr predates ECDSA (1989 vs. 1992); ECDSA was standardized partly to avoid Schnorr's patent.
- "Lamport keys are just too large to matter." They are — 256-bit security requires ~16 KB of key material — but they matter as a conceptual baseline and as quantum-safe building blocks.
