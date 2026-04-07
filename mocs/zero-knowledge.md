# Zero-Knowledge

Zero-knowledge proofs — the cryptographic technique that lets a prover demonstrate knowledge of a secret without revealing it, and the constructions that make this practical at scale.

## Topics

- [[zk-proof-fundamentals]] — what it means for a proof to be zero-knowledge, the completeness/soundness/ZK properties, and interactive vs. non-interactive proofs
- [[fiat-shamir-heuristic]] — the technique for turning interactive sigma protocols into non-interactive proofs by replacing the verifier's random challenge with a hash
- [[zk-snarks-vs-starks]] — a comparison of the two dominant succinct proof families: trusted setup vs. transparent, proof size, verification cost, and quantum resistance
