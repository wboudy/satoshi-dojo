---
title: "Bitcoin Block Structure"
tags: [bitcoin]
confidence: agent-researched
related: [merkle-trees, hash-pointers, proof-of-work, bitcoin-transactions]
prereqs: [merkle-trees, hash-pointers]
week: 4
---

# Bitcoin Block Structure

## Core Idea
A Bitcoin block is a data container that bundles a set of transactions together and anchors them to the chain. Every block has a header that cryptographically commits to its contents and to all preceding blocks. This structure makes tampering with any historical block computationally prohibitive.

## How It Works
The block header contains six fields: the **previous block hash**, the **Merkle root**, a **timestamp**, **difficulty bits**, a **nonce**, and a version number.

The previous block hash is the SHA-256d digest of the preceding block's header. This is the [[hash-pointers]] mechanism that creates the chain — altering any old block changes its hash, which breaks the link to the next block, and every subsequent block thereafter. An attacker would have to redo all the proof-of-work for every block after the tampered one.

The Merkle root is computed by building a [[merkle-trees]] over all transactions in the block. Changing even one byte of any transaction changes the Merkle root, which changes the header hash, which invalidates the [[proof-of-work]] solution. This lets lightweight clients verify a single transaction's inclusion with only a logarithmic-sized proof rather than downloading every transaction.

The nonce is the variable miners iterate over when solving the [[proof-of-work]] puzzle. Miners must find a nonce such that `SHA-256d(header) < target`. The difficulty bits field encodes that target compactly, and the network adjusts it every 2016 blocks to keep block times near 10 minutes.

The **coinbase transaction** is always the first transaction in a block. It has no real inputs — its input field contains arbitrary data chosen by the miner (originally Satoshi used it to embed the Times headline). The coinbase output pays the block reward plus all collected transaction fees to the miner's address. This is how new bitcoin enters circulation; it is the only exception to the rule that every [[bitcoin-transactions]] input must reference a prior unspent output.

Block size is capped (originally 1 MB, later extended with SegWit's block weight limit), which bounds the number of transactions per block and creates the fee market.

## Example
Think of the block header as a sealed envelope: the Merkle root is a fingerprint of everything inside the envelope, the previous block hash is a wax seal stamped with the fingerprint of the last envelope, and the nonce is the combination you had to guess to earn the right to seal it. Changing anything inside forces you to re-guess the combination.

## Key Takeaways
- The previous block hash chains blocks together; altering history requires redoing all subsequent PoW.
- The Merkle root commits the header to every transaction without including them in the header itself.
- The nonce is the PoW solution; difficulty bits encode how hard that puzzle is.
- The coinbase transaction creates new coins; it is the only transaction with no real inputs.
- Block size limits create scarcity of block space and drive the transaction fee market.

## Common Misconceptions
- The nonce alone is not always enough to find a valid hash; miners also vary the coinbase extra-nonce and the timestamp when the 32-bit nonce space is exhausted.
- The coinbase transaction does not "print money" arbitrarily — the protocol enforces the exact subsidy schedule and rejects blocks that overpay.
