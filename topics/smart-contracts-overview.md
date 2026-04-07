---
title: "Smart Contracts Overview"
tags: [ethereum, smart-contracts]
confidence: agent-researched
related: [ethereum-execution-model, bitcoin-script, reentrancy]
prereqs: []
week: 5
---

# Smart Contracts Overview

## Core Idea
Smart contracts are programs stored and executed on a blockchain, first articulated by Nick Szabo in the 1990s under the principle "code is law" — once deployed, the rules encoded in the contract execute exactly as written, without the possibility of human intervention or censorship. They are triggered by transactions and update on-chain state deterministically.

## How It Works
A smart contract is a piece of bytecode stored at an address on the blockchain. When a transaction targets that address, the [[ethereum-execution-model]] runs the contract's code inside the EVM. Every node on the network replays this execution independently and must arrive at the same result — this is the determinism guarantee.

Determinism is enforced by design: there is no randomness (no `Math.random()`, no timestamps as reliable entropy sources), no access to external data, and no race conditions. Given the same starting state and the same input transaction, every node must produce the same output state. This is what allows the network to reach consensus on the new state of the chain.

Smart contracts communicate with each other through internal (virtual) transactions — when contract A calls contract B, the EVM spawns a sub-execution context. These internal calls are not directly visible on the main transaction list but are traceable via execution traces. This inter-contract communication is what enables complex composable protocols (DeFi, DAOs) but also opens the door to attacks like [[reentrancy]].

The "code is law" framing from Szabo means that the contract enforces its own terms automatically. There is no counterparty risk in the traditional sense — you do not need to trust a person to honor the contract, only trust that the code is correct. This shifts risk from execution to the code itself, which is why [[smart-contract-security]] is a first-class concern.

Contrast with [[bitcoin-script]]: Bitcoin has a limited, intentionally non-Turing-complete scripting language for validating spends. Ethereum generalized this to a Turing-complete environment, enabling arbitrary programs — at the cost of greater complexity and attack surface.

## Example
A simple escrow contract: Alice locks 1 ETH into the contract. The contract releases the ETH to Bob only if a condition (e.g., a hash preimage) is provided. No bank, no lawyer — the code enforces the agreement.

## Key Takeaways
- Smart contracts are on-chain programs triggered by transactions.
- Execution is deterministic: same input + same starting state = same output, always.
- "Code is law": enforcement is automatic; correctness of the code is the entire trust surface.
- Inter-contract calls happen via internal transactions; these enable composability.
- No randomness or external data access natively — oracles are required for off-chain data.

## Common Misconceptions
- "Private variables are secret" — they are not. All storage is public on-chain; `private` in Solidity only restricts other contracts from reading it directly, not off-chain observers.
- "Smart contracts are immutable, so they're safe" — immutability means bugs cannot be patched either, unless an upgrade mechanism (like a [[proxy-contracts]] pattern) was designed in from the start.
