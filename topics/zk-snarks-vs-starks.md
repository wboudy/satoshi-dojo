---
title: "ZK-SNARKs vs ZK-STARKs"
tags: [zero-knowledge, cryptography]
confidence: agent-researched
related: [zk-proof-fundamentals, fiat-shamir-heuristic, zk-rollups, tornado-cash, crypto-math-foundations]
prereqs: [zk-proof-fundamentals, crypto-math-foundations]
week: 9
---

# ZK-SNARKs vs ZK-STARKs

## Core Idea
SNARKs and STARKs are two families of succinct [[zk-proof-fundamentals|zero-knowledge proof]] systems. Both produce proofs that can be verified in milliseconds regardless of computation size. The central trade-off: SNARKs produce tiny proofs but require a one-time trusted setup ceremony; STARKs require no trusted setup but produce larger proofs. The word "transparent" in STARKs names exactly this distinction.

## How It Works

**SNARKs — Succinct Non-interactive ARguments of Knowledge**
- Proof size: ~200 bytes (remarkably small).
- Verification time: a few milliseconds on-chain.
- Cryptographic primitive: elliptic curve pairings ([[crypto-math-foundations]]).
- Trusted setup: **required** (see below).
- Quantum resistance: no — security depends on the discrete log hardness of elliptic curves.

**STARKs — Scalable Transparent ARguments of Knowledge**
- Proof size: ~100–200 KB (100–1000× larger than SNARKs).
- Verification time: slightly slower, but still fast.
- Cryptographic primitive: [[hash-functions]] only (collision resistance).
- Trusted setup: none ("transparent").
- Quantum resistance: yes — hash functions are believed to resist quantum attacks.

---

## Trusted Setup — Real Depth

This is the defining feature of SNARKs, and worth understanding precisely.

**What is a structured reference string (SRS)?**
A SNARK prover and verifier share a set of public parameters called the SRS (or common reference string). These parameters encode powers of a secret scalar τ — think `[τ]₁, [τ²]₁, [τ³]₁, ...` embedded in elliptic curve group elements. The prover uses these to commit to polynomials; the verifier uses a small portion of them to check pairings. The critical point: τ itself must never be known to anyone after the setup. It is called **toxic waste**.

**Why is toxic waste dangerous?**
If an attacker knows τ, they can construct proofs for *false statements*. Specifically, they can manufacture fake witnesses that satisfy the verification equation — the cryptographic equivalent of forging any transaction or minting unlimited tokens in a ZK-rollup. The entire security of every proof ever made with those parameters collapses. This is not a theoretical risk: early SNARK systems had this as a hard assumption against even the ceremony coordinators.

**Powers of Tau ceremony (multi-party computation)**
The solution is an MPC ceremony called "Powers of Tau" (named for the powers τ¹, τ², ..., τⁿ that must be computed). The structure:

1. **Round 1:** Participant 1 picks a random secret s₁, computes `[s₁·G], [s₁²·G], ...`, and publishes these along with a proof of knowledge of s₁. Then they destroy s₁.
2. **Round 2:** Participant 2 picks s₂, blindly "multiplies" participant 1's contributions by powers of s₂: `[s₁·s₂·G], [s₁²·s₂²·G], ...`. The combined secret is now s₁·s₂, which neither party knows alone. Participant 2 destroys s₂.
3. **Round N:** After N participants, the final τ = s₁·s₂·...·sₙ. No single participant knows τ.

**The security guarantee:** The ceremony is secure if **at least one participant** is honest and destroys their contribution. Even if every other participant is malicious and colluding, the honest party's secret is blended into τ in a way that cannot be extracted. This is the "1-of-N" trust assumption.

**Zcash's ceremony — Sprout and Sapling**
Zcash, co-founded by Zooko Wilcox, ran the original landmark ceremony for the Sprout parameters in 2016 with six participants. Each used air-gapped hardware, ceremony-specific operating systems booted from dedicated USBs, and theatrical destruction (one participant's hardware was destroyed in a fire; another flew to a remote location). For the Sapling upgrade in 2018, Zcash ran the Powers of Tau ceremony with 87 participants — a far larger pool. Public transcripts allowed anyone to verify each participant's contribution was well-formed. The sheer number of participants made the 1-of-N assumption very practical: an attacker would need to compromise every single one, including participants from adversarial jurisdictions and independent researchers.

**Post-ceremony parameters and reusability**
Once the ceremony concludes, the SRS is fixed and public. Any circuit can be compiled against the universal SRS (in systems like Groth16, a per-circuit "phase 2" ceremony is also needed; in newer systems like PLONK, one universal SRS suffices). The parameters are reused across all proofs forever. A flaw discovered later cannot be patched without an entirely new ceremony.

**STARKs sidestep this entirely.** Their setup is "transparent" — the only public parameters are hash function specifications, which are standardized and require no secret randomness. Anyone can audit the setup by reading a spec. The trade-off is proof size: STARKs use FRI (Fast Reed-Solomon IOP) to prove polynomial evaluations over hash-based commitments, producing much larger proofs than pairing-based SNARKs.

---

## Example
[[tornado-cash]] used Groth16 SNARKs with a Zcash-derived MPC ceremony. A user proves membership in a Merkle tree of deposits without revealing which leaf — the proof is ~200 bytes, cheap to verify on Ethereum. A STARK-based system (like StarkNet's Cairo proofs) would produce a larger proof but needs no ceremony trust assumption.

## Key Takeaways
- SNARKs: tiny proofs, fast verification, require trusted setup, use elliptic curve pairings, not quantum-resistant.
- STARKs: larger proofs, slightly slower verification, no trusted setup, use only hashes, quantum-resistant.
- Toxic waste is the secret scalar τ from SNARK setup — if it leaks, all proofs become forgeable.
- Powers of Tau MPC ceremonies distribute trust across N participants; security requires only one to be honest.
- Zcash's 87-participant Sapling ceremony is the gold standard for real-world trusted setup.
- For new systems where ceremony trust is unacceptable (e.g., rollups securing billions), STARKs or transparent SNARKs (like PLONK with a KZG commitment using a larger ceremony) are preferred.

## Common Misconceptions
- **"SNARKs are insecure because of the trusted setup."** With a large, well-run MPC ceremony, the 1-of-N assumption is extremely practical. The setup doesn't make SNARKs weak — it shifts the security assumption from math alone to math + ceremony integrity.
- **"STARKs are always better."** Proof size matters enormously on-chain. A 200-byte SNARK verification costs ~250k gas; a 200KB STARK costs far more. For high-frequency applications, SNARKs win on cost.
- **"The ceremony only needs to happen once."** True for a given circuit or SRS, but any upgrade to the circuit requires a new phase-2 ceremony (for non-universal systems). Universal setups like PLONK reduce this burden.
