---
title: "Public-Key Cryptography"
tags: [cryptography]
confidence: agent-researched
related: [crypto-math-foundations, digital-signatures, ethereum-execution-model]
prereqs: [crypto-math-foundations]
week: 1
---

# Public-Key Cryptography

## Core Idea
Public-key cryptography (PKC) solves the key distribution problem: two parties who have never met can communicate securely (or authenticate to each other) without sharing a secret in advance. Each participant has a *key pair* — a private key known only to them, and a public key they broadcast freely. The security of the entire system rests on a mathematical one-way function: computing the public key from the private key is fast, but recovering the private key from the public key is computationally infeasible.

## How It Works

**Key Pairs and the Trapdoor.** In elliptic curve PKC (the variant used in Bitcoin and Ethereum):

- *Private key*: a random scalar `d ∈ [1, n-1]`, where `n` is the order of the elliptic curve group.
- *Public key*: the elliptic curve point `Q = d·G`, where `G` is the publicly known base point.

Scalar multiplication `d·G` is computed in `O(log d)` operations via double-and-add — completely tractable for 256-bit `d`. The inverse — given `Q` and `G`, find `d` — is the *Elliptic Curve Discrete Logarithm Problem* (ECDLP), discussed in [[crypto-math-foundations]]. No polynomial-time classical algorithm is known for ECDLP; the best known attacks (Pohlig-Hellman, baby-step giant-step, Pollard rho) all run in roughly `O(√n)` time, which is `O(2^128)` for a 256-bit curve — computationally infeasible.

**Why PKC Beats Passwords for Authentication.** A password system requires the server to store (or verify against) the password, creating a shared secret. If the server is compromised, passwords leak. PKC avoids this entirely:

1. The server stores only the public key `Q`.
2. The user proves identity by producing a [[digital-signatures|digital signature]] with `d` — a computation only possible with the private key.
3. The server verifies the signature against `Q` without ever seeing `d`.
4. Even if the server's database is stolen, the attacker obtains only public keys — computationally useless for impersonation (they cannot sign without `d`).

This also provides *non-repudiation*: because only the holder of `d` can produce a valid signature, the signer cannot later claim they did not sign a message. Passwords do not provide non-repudiation — anyone who knows the password can authenticate.

**Ethereum's Use of PKC.** In [[ethereum-execution-model]], every externally owned account (EOA) is identified by an Ethereum address derived from the public key:

```
address = keccak256(public_key_bytes)[12:]   // rightmost 20 bytes
```

The public key itself is not stored on-chain — only the address is. To authorize a transaction, the EOA holder signs the transaction data with their private key (ECDSA over secp256k1). The network recovers the public key from the signature (ECDSA supports public key recovery), derives the address, and confirms it matches the sender field. No trusted third party is involved: possession of the private key is the sole credential.

**Why You Cannot Recover the Private Key from the Public Key.** The security reduction is direct: if you could invert `Q = d·G` (solve ECDLP), you would break every ECDSA signature scheme, decrypt every ECDH session, and compromise every Ethereum wallet simultaneously. The assumption that this is hard is the single load-bearing pillar of elliptic curve cryptography. It is a *computational hardness assumption*, not a proven theorem — there is no mathematical proof that ECDLP is outside P. However:

1. Decades of cryptanalytic effort have not produced a polynomial-time attack.
2. The best known algorithms require `~2^128` operations on secp256k1.
3. Quantum computers running Shor's algorithm *could* solve ECDLP in polynomial time — this is an active area of post-quantum migration research.

**Key Management Implications.** Because the private key is the sole credential, there is no password-reset mechanism. Losing `d` means losing access permanently. Exposing `d` means losing everything permanently (an attacker can drain all funds). This is why hardware wallets, seed phrases (BIP-39), and hierarchical deterministic key derivation (BIP-32) exist — they are responses to the unforgiving nature of PKC-based authentication.

## Key Takeaways
- Key pair: private key `d` (scalar) and public key `Q = d·G` (elliptic curve point).
- ECDLP hardness means `Q → d` is computationally infeasible; this asymmetry is the entire security basis.
- PKC beats passwords: no shared secret stored anywhere, plus non-repudiation.
- Ethereum addresses are derived from public keys; transaction authorization is ECDSA signature verification.
- Private key loss is permanent and unrecoverable — no trusted third party can help.

## Common Misconceptions
- "The public key is just a compressed form of the private key." They are mathematically related but computationally independent — deriving one from the other in the hard direction is infeasible.
- "PKC is slower than symmetric crypto." Key exchange and signing operations are slower, but once a shared secret is established, symmetric crypto (AES) handles bulk data. PKC is used for authentication and key establishment, not data encryption.
- "My address is my public key." The Ethereum address is a truncated hash of the public key — the public key itself is revealed only when you sign your first transaction.
