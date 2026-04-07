---
title: "Proxy Contracts"
tags: [ethereum, smart-contracts]
confidence: agent-researched
related: [smart-contract-security, ethereum-execution-model, extcodehash]
prereqs: [ethereum-execution-model]
week: 8
---

# Proxy Contracts

## Core Idea
Smart contracts are immutable after deployment — the bytecode stored at an address cannot be altered. The proxy pattern works around this limitation by separating storage from logic: a proxy contract holds all state and forwards every call to a separate implementation contract using `DELEGATECALL`. To "upgrade" the contract, you deploy a new implementation and update the proxy's pointer. The proxy's address and storage remain the same; only the logic changes.

## How It Works
**Why Immutability Is a Problem**
Once deployed, contract bytecode is permanent. Bugs cannot be patched and features cannot be added — unless an upgrade mechanism was designed in from the start. The [[ethereum-execution-model]] offers no built-in upgrade facility. The proxy pattern is the ecosystem's primary answer to this constraint.

**DELEGATECALL**
`DELEGATECALL` is the EVM opcode at the heart of proxy contracts. It executes another contract's code but in the current contract's storage context. When the proxy receives a call, it uses `DELEGATECALL` to run the implementation's code, but all storage reads and writes operate on the proxy's own storage slots. The implementation contract effectively "borrows" the proxy's storage.

This means:
- The proxy's address is what users and other contracts interact with.
- The proxy's storage slot layout is permanent — it cannot change safely.
- The implementation contract's code runs as if it were the proxy's own code.

**The Upgrade Mechanism**
The proxy stores the implementation address in a specific storage slot. An admin function (restricted by access control — see [[smart-contract-security]]) can update this slot to point to a new implementation contract. From the outside world's perspective, the address has not changed; behavior has.

**Storage Layout Compatibility**
This is the most dangerous footgun in proxy upgrades. If version 1 stores `uint256 balance` at slot 0 and `address owner` at slot 1, version 2 must use the exact same layout at the same slots. If version 2 reorders variables or inserts a new variable at slot 0, it will misinterpret the existing data — reading `owner` out of the `balance` slot, for example. This can corrupt all stored state. Upgrade-safe patterns (like OpenZeppelin's `Upgradeable` contracts) use append-only storage layouts and storage gaps to reserve space for future variables.

**Admin Key Management**
The admin address that controls the implementation pointer is a single point of failure. If the admin key is compromised, an attacker can upgrade the implementation to arbitrary malicious code. Most production proxies use timelocks (mandatory delay before an upgrade takes effect) and multisig wallets to mitigate this risk.

**The Purge (EIP-4444)**
EIP-4444 is Ethereum's plan to reduce historical data bloat by pruning execution layer history older than ~one year. Nodes will no longer be required to serve old transaction data. This is worth noting alongside proxy contracts because on-chain contract history and verification tooling may behave differently for old proxy implementations after pruning. The [[ethereum-execution-model]] is designed to evolve, and the proxy pattern's upgrade mechanism is one of the few ways contracts can evolve with it.

The [[extcodehash]] of the proxy's address always reflects the proxy's own (minimal forwarding) bytecode, not the implementation's bytecode. Tools that verify contract code by hash must be aware of which address they are hashing.

## Example
Compound Finance, Uniswap, and most major DeFi protocols use proxy patterns. A user calls `deposit()` on the proxy address — the proxy DELEGATECALL forwards to the implementation, which reads and writes the proxy's storage balances, and the result is committed to the proxy's state.

## Key Takeaways
- Contracts are immutable; the proxy pattern enables upgrades by separating storage (proxy) from logic (implementation).
- `DELEGATECALL` runs the implementation's code in the proxy's storage context.
- Storage layout must be strictly preserved across upgrades — reordering variables corrupts state.
- The admin key controlling the upgrade pointer is a critical trust assumption; use timelocks and multisigs.
- `EXTCODEHASH` on a proxy returns the proxy's bytecode hash, not the implementation's.

## Common Misconceptions
- "Upgrading the implementation changes the contract's address" — False. The proxy address stays the same; only the pointer inside the proxy changes.
- "Proxy contracts are always safer because they can be patched" — They introduce new risks: storage collision, admin key compromise, and unintended behavior from delegatecall context confusion.
