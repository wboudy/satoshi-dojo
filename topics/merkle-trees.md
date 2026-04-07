---
title: "Merkle Trees"
tags: [cryptography, bitcoin]
confidence: agent-researched
related: [hash-functions, bitcoin-block-structure]
prereqs: [hash-functions]
week: 2
---

# Merkle Trees

## Core Idea
A Merkle tree is a binary tree where every leaf node holds the hash of a data block and every internal node holds the hash of its two children. The root — the Merkle root — is a single 32-byte value that cryptographically commits to the entire dataset. Changing any single leaf changes the root, making tampering immediately detectable. Bitcoin embeds a Merkle root of all transactions in each block header, binding the header to its transaction set.

## How It Works

**Construction.** Given `n` data items `d_1, d_2, ..., d_n`:

1. Compute leaf hashes: `L_i = H(d_i)` for each item.
2. If `n` is odd, duplicate the last leaf (Bitcoin's convention).
3. Build the tree bottom-up: each parent `P = H(left_child || right_child)`, where `||` denotes concatenation.
4. Repeat until one node remains — the Merkle root `r`.

The Merkle root has the same size as a single hash output regardless of how many leaves are in the tree. A Bitcoin block header is only 80 bytes, yet its 4-byte `hashMerkleRoot` field (actually 32 bytes in the raw format) binds it to potentially thousands of transactions.

**Tamper Evidence via Collision Resistance.** Suppose an attacker changes transaction `d_i` to `d_i'`. Then `L_i' = H(d_i') ≠ L_i` (with overwhelming probability, by the collision resistance of [[hash-functions]]). This change propagates up: every ancestor of `L_i` recomputes to a different value, and the root changes. To produce a tampered tree with the *same* root, the attacker would need to find a hash collision — assumed to be computationally infeasible. The Merkle tree inherits collision resistance from the underlying `H`.

**Inclusion Proofs (Merkle Proofs).** One of the most powerful features: you can prove that a specific item `d_i` is in the tree using only `O(log n)` hashes, not the full dataset.

To prove `d_3` is in a tree of 8 leaves, provide:
- `d_3` itself (the claimed leaf)
- The sibling hash at each level on the path to the root: `L_4`, `H(L_1 || L_2)`, `H(H(L_5||L_6) || H(L_7||L_8))`

The verifier recomputes the path to the root and checks it matches the known root. This is how Bitcoin's Simplified Payment Verification (SPV) works — a lightweight node downloads only block headers (containing Merkle roots) and requests inclusion proofs for specific transactions, avoiding downloading gigabytes of block data. See [[bitcoin-block-structure]] for how this fits into the full header format.

**Relationship to Hash Pointers.** A Merkle tree is a special case of a tree built from [[hash-pointers]]: each parent contains a hash pointer to each of its children. The root is a hash pointer to the entire tree. Any modification to any node is detectable by recomputing upward.

**Merkle Roots in Practice.**
- *Bitcoin*: The `hashMerkleRoot` field in every block header commits to all transactions in that block. Mining commits to the root, so miners cannot swap transactions after PoW is found.
- *Ethereum*: Ethereum uses Patricia-Merkle Tries (a more complex variant) for the state root, transaction root, and receipt root — three separate roots appear in each block header.
- *Git*: Git's content-addressable object store is conceptually a Merkle DAG — each commit hashes its tree of files, making the commit ID a content fingerprint.

## Key Takeaways
- The Merkle root is a constant-size cryptographic commitment to an arbitrarily large dataset.
- Tamper evidence is inherited directly from the collision resistance of the underlying hash function.
- Inclusion proofs are `O(log n)` hashes — enabling lightweight clients to verify membership without downloading the full dataset.
- Bitcoin block headers commit to transactions via the Merkle root; this is fundamental to SPV security.
- Ethereum extends Merkle trees to Patricia tries to handle key-value state efficiently.

## Common Misconceptions
- "Merkle proofs prove absence." Standard Merkle inclusion proofs prove *membership* only. Proving non-membership requires a sorted structure (like a sparse Merkle tree or Merkle Patricia trie).
- "Changing one leaf only affects one hash." It affects one hash per level — `O(log n)` hashes total — which is why the root always changes.
