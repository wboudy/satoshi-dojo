---
title: "Bitcoin Transactions"
tags: [bitcoin]
confidence: agent-researched
related: [bitcoin-script, bitcoin-block-structure, fork-resolution, 51-percent-attack]
prereqs: [bitcoin-script]
week: 3
---

# Bitcoin Transactions

## Core Idea
Bitcoin does not track account balances. Instead, ownership is represented as **Unspent Transaction Outputs (UTXOs)** — discrete chunks of bitcoin that sit in the UTXO set until consumed. Every transaction destroys some UTXOs and creates new ones. This model makes validation stateless and parallelizable.

## How It Works
A transaction has a list of **inputs** and a list of **outputs**. Each input references a previous output by its transaction ID and output index, and provides a [[bitcoin-script]] unlocking script (scriptSig) to prove the right to spend it. Each output specifies an amount and a locking script (scriptPubKey) defining who can spend it next.

The rule is: `sum(inputs) >= sum(outputs)`. The difference is the **transaction fee**, collected by the miner who includes the transaction in a block. There is no explicit "fee" field — it is implicit in the arithmetic. This creates a market: senders compete for limited [[bitcoin-block-structure]] block space by offering higher fees during congestion.

**Double-spend prevention** is handled by the UTXO set. Every full node maintains this set in memory. When a transaction arrives, the node checks: (1) do the referenced outputs exist in the UTXO set, (2) are they unspent, (3) do the unlocking scripts satisfy the locking scripts, and (4) do the amounts add up. If a second transaction tries to spend the same output, the node rejects it — the output is already marked spent. This is why Bitcoin nodes must stay in sync on UTXO state.

**Transaction finality** is probabilistic, not instant. The most recent block is easily rewritten — a competing fork that is one block longer will orphan it (see [[fork-resolution]]). As blocks pile on top of a transaction, rewriting history requires outpacing the honest chain from that point forward. At six confirmations, even a miner with substantial hash power (see [[51-percent-attack]]) would need extraordinary luck to succeed. Six confirmations is the informal standard for high-value transactions; small payments often accept one or two.

Transaction validation rules are enforced independently by every full node. There is no central authority. If a transaction is invalid, it simply will not propagate through the [[bitcoin-p2p-network]] and no miner will include it.

## Example
Alice holds a UTXO worth 1 BTC. She creates a transaction with one input (that UTXO) and two outputs: 0.7 BTC to Bob's address and 0.29 BTC back to herself as change. The remaining 0.01 BTC is the fee. The miner who includes this transaction collects that 0.01 BTC via the coinbase. After one confirmation the transaction is in a block; after six it is considered settled.

## Key Takeaways
- Bitcoin uses UTXOs, not account balances; spending destroys old UTXOs and creates new ones.
- Transaction fees are implicit: `fee = sum(inputs) - sum(outputs)`.
- The UTXO set is the authoritative record of what can be spent; double-spends are caught here.
- Finality is probabilistic; six confirmations is the community standard for safety.
- Every full node validates independently — there is no trusted third party.

## Common Misconceptions
- "Change goes back to the sender automatically" — the sender must explicitly create a change output; any unclaimed amount becomes the miner's fee.
- "One confirmation is final" — the most recent block is the most vulnerable to reorganization; finality increases with depth.
