---
title: "Hash Pointers"
tags: [cryptography, data-structures]
confidence: agent-researched
related: [hash-functions, bitcoin-block-structure, merkle-trees]
prereqs: [hash-functions]
week: 2
---

# Hash Pointers

## Core Idea
A hash pointer is a pair `(pointer, hash)` where `pointer` is a memory or storage address pointing to some data, and `hash` is the cryptographic hash of that data. It lets you retrieve the data *and* verify it has not been modified since the pointer was created. Ordinary pointers tell you where data is; hash pointers tell you where data is *and* what it should look like.

## How It Works

**The Primitive.** Let `p` be a pointer to block `B` and `h = H(B)`. The hash pointer `HP = (p, h)` allows any holder to:
1. Fetch `B` using `p`.
2. Compute `H(B)` locally.
3. Check that `H(B) == h`. If the check fails, the data has been tampered with.

The security guarantee inherits from the collision resistance of [[hash-functions]]: an adversary cannot produce a modified `B'` with `H(B') = h` without finding a collision in `H`.

**Blockchain as a Linked List of Hash Pointers.** The most famous application is the blockchain data structure itself. Each block `B_i` contains a hash pointer to the previous block `B_{i-1}`: `HP_i = (addr(B_{i-1}), H(B_{i-1}))`. This creates a chain:

```
B_0 (genesis) ← HP_1 ← B_1 ← HP_2 ← B_2 ← ... ← HP_n ← B_n (head)
```

The "arrow" here is a hash pointer embedded in the block header. See [[bitcoin-block-structure]] for the exact field (`hashPrevBlock`) in the Bitcoin block header format.

**Tamper Evidence Propagates Backward.** Suppose an attacker modifies block `B_k` to `B_k'`. Then `H(B_k') ≠ H(B_k)`. But `B_{k+1}` contains `H(B_k)` in its header — so `B_{k+1}` now fails its hash pointer check. To fix this, the attacker must also change `B_{k+1}`, but then `B_{k+2}` fails, and so on all the way to the head. To produce a valid tampered chain, the attacker must redo all blocks from `k` to the current head — in Bitcoin, this means redoing all the proof-of-work, which is prohibitively expensive. This is the core of Bitcoin's tamper-resistance argument: the hash pointer chain, combined with PoW, makes history rewriting computationally infeasible.

**Relationship to Merkle Trees.** A [[merkle-trees|Merkle tree]] is a tree built from hash pointers — each parent node contains hash pointers to its two children. A blockchain is a list built from hash pointers — each block contains a hash pointer to its predecessor. Both structures provide the same guarantee: changing any node invalidates all nodes "above" it (toward the root or the head). The difference is shape: a tree for parallel data (transactions in a block), a list for sequential data (blocks over time).

**Hash Pointers in Practice.**
- *Bitcoin block headers*: The 32-byte `hashPrevBlock` field is literally a hash pointer — it stores `SHA256(SHA256(previous_header))` and is used for retrieval + verification.
- *Git commits*: Each git commit stores the SHA-1 (now SHA-256 in newer repos) of its parent commit — a hash pointer. This is why `git log` can detect corruption: any modified commit changes its hash, breaking the chain.
- *Authenticated data structures*: Hash pointers are the building block for any authenticated data structure — skip lists, tries, and append-only logs all use them to allow untrusted servers to serve data that clients can verify.

**Why Not Just Regular Hashes?** A plain hash proves integrity but not location. A regular pointer tells you location but not integrity. The hash pointer combines both: you can ask an untrusted storage provider for block `B_k`, receive an answer, and verify it locally without trusting the provider. This is why light clients in [[bitcoin-block-structure]] can operate securely without storing the full chain.

## Key Takeaways
- A hash pointer = address + hash of the data at that address.
- Fetch with the pointer, verify with the hash — no trust in the storage provider required.
- Blockchain is a linked list of hash pointers; modifying any block invalidates all subsequent blocks.
- The tamper-evidence property is a direct consequence of hash collision resistance.
- Git, certificate transparency logs, and blockchain all use this structure.

## Common Misconceptions
- "Hash pointers are encryption." They provide integrity, not confidentiality. Anyone who retrieves the data can read it.
- "You need the full chain to detect tampering." You only need the head hash (or any trusted checkpoint) — discrepancies propagate forward from any tampered block.
