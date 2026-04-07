---
title: "Tornado Cash"
tags: [privacy, ethereum, zero-knowledge]
confidence: agent-researched
related: [commitment-schemes, nullifiers, zk-proof-fundamentals, mixers-and-tumblers, privacy-fundamentals]
prereqs: [commitment-schemes, zk-proof-fundamentals, nullifiers]
week: 9
---

# Tornado Cash

## Core Idea
Tornado Cash is a decentralized Ethereum mixer that uses ZK-SNARK proofs and cryptographic commitments to break the on-chain link between depositor and withdrawer. Unlike centralized mixers, no operator has access to the mapping between deposits and withdrawals — the privacy guarantee is enforced by the smart contract and cryptographic soundness, not by trusting a third party.

## How It Works
**Deposit protocol:**
1. Alice chooses two random secrets: sk1 and sk2.
2. She computes a note commitment: h = H(sk1 || sk2), where H is a hash function (in practice, Pedersen hash or MiMC for ZK-friendliness).
3. She sends h along with her ETH to the Tornado Cash contract.
4. The contract appends h to an append-only Merkle tree of all commitments.

At this point, Alice's deposit is recorded as a hash — no funds are associated with her address beyond what is already public on-chain.

**Withdrawal protocol:**
1. Alice derives her nullifier from her secrets: nullifier = H(sk2) (a value uniquely tied to this deposit but not linkable to h without knowing sk1, sk2).
2. She constructs a ZK proof (off-chain) proving the following statement: "I know sk1 and sk2 such that H(sk1 || sk2) is a leaf in the commitment Merkle tree" — **without revealing which leaf**.
3. She submits the nullifier and the ZK proof (plus a recipient address) to the contract.
4. The contract checks:
   - (1) The nullifier has not been used before (prevents double-spending — see [[nullifiers]])
   - (2) The ZK proof is valid against the current Merkle root
5. If both checks pass, the contract sends ETH to the recipient address.

**Why this preserves privacy**: The contract learns only that *someone* who made a valid deposit is withdrawing. Because the ZK proof reveals nothing about which commitment is being spent, the contract cannot link withdrawal to deposit. The anonymity set is the full set of depositors in the pool.

**Why this prevents fraud**: The ZK proof is a [[zk-proof-fundamentals]] soundness guarantee — Alice cannot produce a valid proof without actually knowing sk1 and sk2 for a commitment in the tree. She cannot fake a deposit or drain others' funds.

The [[commitment-schemes]] used here have two properties: hiding (the contract cannot extract sk1, sk2 from h) and binding (Alice cannot change what she committed to after deposit).

**OFAC sanctions and legal status**: In August 2022, the U.S. Treasury's OFAC added Tornado Cash smart contract addresses to the SDN (Specially Designated Nationals) list — the first time immutable smart contract code was sanctioned. Developers were arrested. A federal appeals court (5th Circuit, 2024) partially ruled that immutable smart contracts cannot be "property" subject to OFAC sanctions, but the legal situation remains contested. Tornado Cash is a major exam topic precisely because it sits at the intersection of cryptographic privacy guarantees, decentralized governance, and government regulatory authority.

## Example
Alice deposits 1 ETH. The Merkle tree now has her commitment h among 999 others. Two weeks later, using a new browser and Tor, she generates a ZK proof and withdraws 1 ETH to a fresh address. The contract verifies her proof and releases funds. A chain analyst sees 1000 deposits and 1000 withdrawals — all proofs valid, none linkable to specific deposits.

## Key Takeaways
- Deposit commits to secrets via hash; withdrawal proves knowledge of those secrets in ZK without revealing which deposit
- Nullifiers prevent double-spending: each deposit can only be withdrawn once
- No operator has a mapping between deposits and withdrawals — privacy is cryptographic, not policy-based
- Anonymity set = number of active depositors; larger pool = stronger privacy
- OFAC sanctions (2022) made Tornado Cash a landmark legal case for decentralized protocol governance
- The 5th Circuit ruling raised unresolved questions about whether smart contract code is "property" under U.S. law

## Common Misconceptions
Tornado Cash does not hide that a withdrawal occurred — it is visible on-chain. It hides *which deposit* corresponds to that withdrawal. Additionally, small pools or distinctive deposit amounts can still leak information through timing and amount correlation.
