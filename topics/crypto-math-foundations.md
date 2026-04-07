---
title: "Cryptographic Math Foundations"
tags: [cryptography, math]
confidence: agent-researched
related: [digital-signatures, public-key-cryptography, zk-proof-fundamentals]
prereqs: []
week: 1
---

# Cryptographic Math Foundations

## Core Idea
Modern blockchain cryptography is built on a few hard mathematical problems that are easy to compute in one direction but computationally infeasible to reverse. Modular arithmetic and elliptic curves give us the structures where these one-way functions live. Without these foundations, there is no secure key generation, no digital signature, and no zero-knowledge proof.

## How It Works

**Modular Arithmetic.** All arithmetic in cryptography happens modulo a prime `p`. The notation `a ≡ b (mod p)` means `a` and `b` leave the same remainder when divided by `p`. Because we work in a finite set `{0, 1, ..., p-1}`, every element has a multiplicative inverse (by Fermat's Little Theorem: `a^(p-1) ≡ 1 (mod p)`), making division well-defined. This finite world is called `Z_p` or `GF(p)` — a finite field.

**Groups and Generators.** A group is a set with a binary operation (like addition or multiplication) that is closed, associative, has an identity, and has inverses. The multiplicative group `Z_p*` has order `p-1`. A generator `g` of a group `G` is an element such that repeated application of the operation eventually hits every element: `{g^1, g^2, ..., g^(p-1)} = G`. The smallest `k` such that `g^k = identity` is the *order* of `g`. Choosing a generator of prime order is a standard security requirement in constructions like [[digital-signatures]].

**The Discrete Logarithm Problem (DLP).** Given `g`, `p`, and `y = g^x (mod p)`, find `x`. Computing `y` from `x` takes `O(log x)` multiplications (fast exponentiation). Finding `x` from `y` has no known polynomial-time algorithm for large `p` — the best classical attacks run in sub-exponential but super-polynomial time (`L_p[1/2, c]`). This asymmetry is the security assumption underlying [[public-key-cryptography]] and most classical signature schemes.

**Elliptic Curves.** An elliptic curve over a field is defined by `y^2 = x^3 + ax + b (mod p)` (with `4a^3 + 27b^2 ≠ 0` to avoid singularities). The set of points satisfying this equation, together with a special "point at infinity" `O`, forms an abelian group under a geometric addition law:

- *Point addition*: Given two points `P` and `Q`, draw the line through them, find the third intersection with the curve, then reflect over the x-axis to get `P + Q`.
- *Point doubling*: When `P = Q`, use the tangent line.
- *Scalar multiplication*: `kP = P + P + ... + P` (k times). Computed efficiently via double-and-add in `O(log k)` operations.

**The Elliptic Curve Discrete Log Problem (ECDLP).** Given a base point `G` and the public point `Q = kG`, find `k`. This is believed to be harder than the DLP over `Z_p*` for the same key size — a 256-bit elliptic curve provides roughly the same security as a 3072-bit RSA key. Bitcoin and Ethereum both use the secp256k1 curve (`a=0`, `b=7`, prime `p = 2^256 - 2^32 - 977`).

**Why This Matters for Blockchain.** Every wallet address is derived from a public key, which is a point on secp256k1. Every transaction is authorized by an ECDSA signature that proves knowledge of the scalar `k` without revealing it. [[zk-proof-fundamentals]] extend these ideas further, using group structure to prove arbitrary statements about secrets.

## Key Takeaways
- Finite fields give us well-defined arithmetic over bounded sets; primes are chosen so every nonzero element is invertible.
- A generator of prime-order subgroup is essential for security — it ensures the group has no small-subgroup vulnerabilities.
- DLP and ECDLP are the hardness assumptions behind most blockchain cryptography; no polynomial-time classical algorithm is known.
- Scalar multiplication `kG` is the "one-way function" of elliptic curve crypto: fast to compute, infeasible to invert.
- secp256k1 is the specific curve used by Bitcoin and Ethereum.

## Common Misconceptions
- "Elliptic curves are about ellipses." They are not. The name comes from elliptic integrals; the curves themselves look nothing like ellipses.
- "Bigger modulus always means more security." Elliptic curves break this intuition — 256 bits on the right curve outperforms 2048-bit RSA.
- "The discrete log is provably hard." It is conjectured hard; there is no formal proof that `P ≠ NP` or that DLP is outside P.
