# HW1b Reference Summary — Minimum Viable Blockchain

## Overview

Pair programming assignment (Python), submitted Feb 26, 2026. Built a simulation of Bitcoin's core mechanics across 7 source files: `script.py`, `transaction.py`, `wallet.py`, `merkle.py`, `block.py`, `blockchain.py`, `node.py`. Uses `pynacl` for EdDSA signing (Bitcoin uses ECDSA). Autograded via Gradescope.

## What Was Implemented

### Script Execution (P2PKH)

- `script.py` implements `sha256_hash()` and `verify_p2pkh()` as the required core
- `ScriptInterpreter` (full stack-based evaluator) was extra credit — may or may not be present
- Scripts are plaintext string lists, not binary opcodes
- scriptPubKey (locking): `[OP_DUP, OP_HASH256, <pubKeyHash>, OP_EQUALVERIFY, OP_CHECKSIG]`
- scriptSig (unlocking): `[<signature>, <pubKey>]`
- Execution: concatenate unlocking + locking script, run on a stack; valid if final stack is truthy
- `OP_HASH256` uses single sha256 (not double) on the pubKey
- pubKeyHash is sha256(publicKey) encoded as 40-char hex

### UTXO Model & Transactions

- `transaction.py` models inputs and outputs; transaction ID is SHA256 of serialized transaction bytes
- Inputs reference a prior transaction number and a specific output index
- Validation checks: correct tx hash, input tx exists on-chain, output index exists, pubkey matches and verifies signature, no double-spend, input sum equals output sum
- `blockchain.py` is a container holding the chain and its UTXO set

### Merkle Trees

- `merkle.py` builds the tree bottom-up using `double_sha256` (sha256 of sha256)
- Odd leaf counts padded with `ZERO_HASH = '0' * 64` (32 zero bytes)
- Parent nodes: `double_sha256(left_bytes + right_bytes)`
- Merkle root stored in block header

### Mining & Proof of Work

- Valid block requires: `block_hash <= 0x07FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF`
- Miner increments nonce until hash meets target
- Block structure: `{prev, merkle_root, nonce, txs[]}`

### Fork Handling (Nakamoto Consensus)

- Longest chain wins; node always builds on the longest valid chain it knows
- Equal-length chains: keep the first seen, only switch if a rival chain becomes strictly longer
- On reorg: UTXOs spent in orphaned blocks are restored to the UTXO set
- Orphaned block transactions do not go back to a mempool (not implemented)

### Coinbase Transactions

- Empty input list, no signature required
- Outputs create new UTXOs; total output value <= 50 coins (block reward)
- Must be the first (and only first) transaction in a block
- Genesis block provided by autograder; node initializes UTXO set from its coinbase outputs

### Node Behavior (`node.py`)

- Receives genesis block from autograder; initializes chain and UTXO set from it
- Creates and signs transactions via `wallet.py`
- Mines blocks: validate tx, build block with `prev` = tip hash, search nonce for valid PoW
- Accepts external blocks: verify PoW, verify prev hash, validate all transactions in order, append to chain
- Handles forks and UTXO set reconciliation on chain switches
- Processes multiple transactions per block; intra-block spending allowed (later tx can spend earlier tx's output in same block); validates in order with a temporary UTXO set

## Topics This Maps To

- `hash-functions.md`
- `bitcoin-script.md`
- `bitcoin-transactions.md`
- `merkle-trees.md`
- `proof-of-work.md`
- `bitcoin-block-structure.md`
- `fork-resolution.md`
- `digital-signatures.md`
- `public-key-cryptography.md`
- `distributed-consensus.md`
- `51-percent-attack.md`
- `hash-pointers.md`
- `bitcoin-p2p-network.md`
