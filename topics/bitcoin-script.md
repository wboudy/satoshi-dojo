---
title: "Bitcoin Script"
tags: [bitcoin]
confidence: agent-researched
related: [digital-signatures, hash-functions, bitcoin-transactions, smart-contracts-overview]
prereqs: [digital-signatures, hash-functions]
week: 4
---

# Bitcoin Script

## Core Idea
Bitcoin Script is a stack-based, intentionally limited programming language that defines the conditions under which coins can be spent. It is not Turing-complete — there are no loops, no global state, and no randomness — making scripts fully deterministic and safe to execute on every node in the network without risk of infinite loops or side effects.

## How It Works
Every [[bitcoin-transactions]] output carries a **scriptPubKey** (locking script) that encodes the spending conditions. When someone wants to spend that output, they provide a **scriptSig** (unlocking script) in their input. The two scripts are concatenated and executed on a shared stack; if the stack's top value is nonzero (truthy) after execution, the spend is valid.

Execution is purely stack-based: opcodes push data, pop operands, and push results. Because there are no loops, script execution always terminates in a bounded number of steps — critical for a network where thousands of nodes must validate every transaction independently.

**P2PKH (Pay-to-Public-Key-Hash)** is the most common pattern. The locking script is:
```
OP_DUP OP_HASH160 <pubKeyHash> OP_EQUALVERIFY OP_CHECKSIG
```
The unlocking script provides `<sig> <pubKey>`. Execution duplicates the public key, hashes it with [[hash-functions]] (HASH160 = RIPEMD-160(SHA-256(pubKey))), checks it equals the embedded hash, then verifies the [[digital-signatures]] against the transaction data. Only the holder of the private key can produce a valid signature.

A key insight: **not every locking script requires a digital signature**. A hash puzzle locks coins to anyone who can reveal a preimage: `OP_HASH256 <hash> OP_EQUAL`. An anyone-can-spend script is simply `OP_TRUE`. These are valid Bitcoin scripts; the protocol does not mandate signature checking — it only requires the final stack to be truthy. This flexibility is how [[smart-contracts-overview]] primitives are built on Bitcoin.

Script's lack of Turing-completeness is a deliberate security trade-off. It rules out complex on-chain computation but also rules out an entire class of bugs — re-entrancy attacks, unbounded gas consumption, and non-deterministic outcomes cannot exist in Bitcoin Script.

## Example
Imagine a locked box (scriptPubKey) that says "open me by showing a key that fits this keyhole and signing your name." The scriptSig is the key and the signature. The "executor" (every full node) tries the combination: insert key, check it fits the lock shape, verify the signature. If both checks pass, the box opens and the coins move.

## Key Takeaways
- Bitcoin Script is stack-based, non-Turing-complete, stateless, and deterministic.
- scriptPubKey locks; scriptSig unlocks. Both are executed together on a single stack.
- P2PKH uses OP_DUP, OP_HASH160, OP_EQUALVERIFY, OP_CHECKSIG to enforce key ownership.
- Signatures are not required — the protocol only requires a truthy stack top.
- No loops means execution always terminates; this is a security feature, not a limitation.

## Common Misconceptions
- "Bitcoin can't do smart contracts" — Bitcoin Script is a smart contract language; it is just intentionally restricted compared to Ethereum's EVM.
- "scriptSig and scriptPubKey run separately" — they are concatenated and run as one continuous script on a shared stack (with some sandboxing nuances added later for P2SH/SegWit).
