---
title: "Contract Address Computation"
tags: [ethereum, smart-contracts]
confidence: agent-researched
related: [ethereum-execution-model, hash-functions, extcodehash]
prereqs: [ethereum-execution-model, hash-functions]
week: 6
---

# Contract Address Computation

## Core Idea
When a smart contract is deployed to Ethereum, its address is not random — it is computed deterministically from the deployer's address and either a nonce (CREATE) or a salt plus the contract's bytecode (CREATE2). Knowing the formula means you can predict a contract's address before it is deployed, which has major implications for protocol design, security, and testing.

## How It Works
**CREATE (the default)**
When you deploy a contract with a standard deployment transaction, the address is computed as:

```
address = keccak256(RLP(sender_address, nonce))[12:]
```

The inputs are the deployer's address and their current account nonce (how many transactions they have sent). The result is keccak256-hashed, and the last 20 bytes become the contract address.

Key implications:
- The address is predictable if you know the deployer's nonce at deployment time.
- Nonces are sequential and must increment one at a time — you cannot skip a nonce.
- If another transaction is sent before the deployment, the nonce changes and so does the resulting contract address. This makes address pre-computation fragile in adversarial or multi-step deployment scenarios.

See [[hash-functions]] for the properties of keccak256 that make this a one-way commitment.

**CREATE2 (EIP-1014)**
CREATE2 uses a different formula:

```
address = keccak256(0xFF || sender_address || salt || keccak256(bytecode))[12:]
```

The inputs are: a fixed prefix byte `0xFF` (to prevent collision with CREATE addresses), the deployer's address, a 32-byte `salt` chosen by the deployer, and the keccak256 hash of the contract's initialization bytecode.

Key implications:
- The address depends on the code content, not on a nonce.
- **Counterfactual deployment**: you can tell users "this contract will be at address X" before it is deployed. Funds or permissions can be set up pointing to X ahead of time.
- If the same deployer uses the same salt and the same bytecode, they will always get the same address. Redeploying (after a selfdestruct) is possible as long as the bytecode is the same.
- **Collision risk**: if two parties deploy different contracts with the same CREATE2 parameters, they collide at the same address. This is usually not a concern in practice (salts are chosen by the deployer), but careless salt management can create vulnerabilities.

See [[extcodehash]] for a security pitfall: a contract can behave differently during its constructor than after deployment, which affects how you verify what lives at a CREATE2-computed address.

The [[ethereum-execution-model]] records the nonce per account in the global state trie, which is why CREATE addresses are tied to deployment order.

**This was a full exam question on the practice midterm** — know both formulas cold.

## Example
A protocol wants users to pre-fund a contract before deployment. Using CREATE2, the protocol publishes the salt and bytecode hash. Users can verify the future address independently and send funds to it. The contract is deployed later, and it is already funded upon arrival.

## Key Takeaways
- CREATE address: `keccak256(sender, nonce)` — depends on how many transactions the deployer has sent.
- CREATE2 address: `keccak256(0xFF, sender, salt, keccak256(bytecode))` — depends on code and chosen salt.
- CREATE2 enables counterfactual deployment: know the address before deploying.
- CREATE is simpler; CREATE2 is more flexible but requires careful salt management.
- Same salt + same bytecode + same deployer = same address every time (useful for re-deploys, risky if misused).
