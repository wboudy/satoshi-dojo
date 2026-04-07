---
title: "Quantum Threats to Cryptography"
tags: [cryptography, security]
confidence: agent-researched
related: [public-key-cryptography, digital-signatures, hash-functions]
prereqs: [public-key-cryptography, hash-functions]
week: 11
---

# Quantum Threats to Cryptography

## Core Idea
Quantum computers threaten the cryptographic foundations of Bitcoin and most blockchains by breaking the hard-math problems that secure keys and signatures. Two algorithms — Shor's and Grover's — pose distinct but complementary risks to asymmetric cryptography and hash functions respectively. Large-scale quantum computers capable of executing these attacks are likely decades away, but the threat is already shaping long-term security planning.

## How It Works
**Shor's algorithm** runs in polynomial time on a quantum computer and can factor large integers or solve the discrete logarithm problem efficiently. This directly breaks [[public-key-cryptography]]: RSA relies on the difficulty of integer factorization, and ECDSA (used in Bitcoin) relies on elliptic curve discrete logarithm hardness. A sufficiently powerful quantum computer could derive a private key from a known public key, allowing an attacker to forge [[digital-signatures]] and spend anyone's funds. Bitcoin addresses that have been used (and thus have an exposed public key on-chain) are the most immediately vulnerable.

**Grover's algorithm** offers a quadratic speedup for searching unsorted databases — O(√N) instead of O(N). Applied to [[hash-functions]], it effectively halves the security level in bits: a 256-bit hash like SHA-256 would drop to roughly 128 bits of effective security. This weakens proof-of-work mining and preimage resistance, but 128 bits is still considered computationally infeasible with any realistic hardware, so Grover's is a lesser near-term concern than Shor's.

**Mitigation strategies** fall into two categories. The first is simply increasing key sizes, which raises the cost for a quantum attacker without changing the underlying algorithm. The second — and more robust — is post-quantum cryptography (PQC): new cryptographic schemes built on problems believed to be hard even for quantum computers. Leading candidates include lattice-based schemes (CRYSTALS-Kyber, CRYSTALS-Dilithium) and hash-based signatures like Lamport one-time signatures, which derive security purely from the collision resistance of [[hash-functions]]. NIST finalized its first set of PQC standards in 2024.

**"Harvest now, decrypt later"** is an active threat even before quantum computers arrive: adversaries can record encrypted traffic or blockchain data today and decrypt it once quantum hardware matures. For blockchains, this means long-dormant addresses with exposed public keys could become targets in the future, even if a quantum computer doesn't exist yet.

## Key Takeaways
- Shor's algorithm breaks RSA and ECDSA by solving factoring/discrete-log in polynomial time, threatening private key security
- Grover's algorithm halves effective hash security (256-bit → ~128-bit), a concern but not an immediate crisis
- Any Bitcoin address whose public key has been broadcast on-chain is theoretically vulnerable to a future quantum attack
- Post-quantum cryptography (lattice-based, hash-based) offers quantum-resistant alternatives being standardized now
- The "harvest now, decrypt later" threat makes the timeline less important than it first appears — preparation should start before quantum computers arrive
