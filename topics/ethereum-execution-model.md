---
title: "Ethereum Execution Model"
tags: [ethereum]
confidence: agent-researched
related: [smart-contracts-overview, bitcoin-transactions, contract-address-computation, proof-of-stake]
prereqs: [smart-contracts-overview]
week: 5
---

# Ethereum Execution Model

## Core Idea
Ethereum uses an account-based model rather than Bitcoin's UTXO model. Every address on Ethereum is an account with a balance, and contract accounts additionally have persistent storage and executable bytecode. The Ethereum Virtual Machine (EVM) executes that bytecode, with gas metering every computational step to prevent abuse and price execution.

## How It Works
**Account Model vs. UTXO**
In Bitcoin's [[bitcoin-transactions]] UTXO model, there are no accounts — only unspent outputs. To spend, you consume outputs and create new ones. Ethereum takes a different approach: accounts persist, holding a balance in wei and (for contracts) a key-value storage trie. You do not "consume" accounts; you update them. This makes it straightforward to write stateful programs but requires the network to maintain a global state trie.

**The EVM**
The Ethereum Virtual Machine is a stack-based, sandboxed runtime that executes the bytecode stored at contract addresses. It has its own instruction set (opcodes) and operates on 256-bit words. Every opcode has an assigned gas cost. When a transaction triggers a contract, the EVM runs the bytecode sequentially until it returns, reverts, or runs out of gas. [[smart-contracts-overview]] are the programs running in this environment.

**Gas**
Gas is the unit of computation. Every EVM opcode costs a specific amount of gas; storage writes are expensive, arithmetic is cheap. This serves two purposes: (1) it meters computation to prevent infinite loops — if you run out of gas, the transaction reverts (state changes roll back, but the fee is still paid); (2) transaction fees = `gas_used × gas_price`, which compensates validators and acts as anti-spam. Without gas, a single transaction could halt the entire network.

**Mempool**
Before a transaction is included in a block, it sits in the mempool — a holding area of pending transactions maintained by nodes. Validators (post-[[proof-of-stake]] merge) select transactions from the mempool, typically prioritizing higher gas prices (tips). The mempool is public, which enables MEV (maximal extractable value) and front-running.

**All State is Public**
This is a crucial security point: there are no secrets on-chain. The `private` keyword in Solidity prevents other contracts from reading a variable directly, but anyone can inspect raw storage slots using `eth_getStorageAt`. Secrets, private keys, or sensitive data must never be stored in contract storage. See [[contract-address-computation]] for how deterministic address derivation relates to on-chain predictability.

## Example
Alice sends a transaction calling `transfer(Bob, 100)` on a token contract. The EVM loads the contract bytecode, executes the function, deducts 100 from Alice's storage slot, adds 100 to Bob's, and the transaction costs Alice `gas_used × gas_price` in ETH.

## Key Takeaways
- Ethereum accounts (EOAs and contracts) hold balance + optional storage + optional code.
- The EVM is a deterministic, sandboxed, stack-based virtual machine executing bytecode.
- Gas meters every computation step; running out of gas reverts all state changes.
- The mempool is the queue of pending transactions — it is public.
- All on-chain storage is readable by anyone; `private` in Solidity is not encryption.
- Transaction fees = `gas_used × gas_price`; they compensate validators and deter spam.
