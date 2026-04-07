# Practice Midterm (Fall 2024)

## Exam Info

- **Course:** JHU 601.441 / 601.641 — Blockchains and Cryptocurrencies
- **Instructor:** Matthew Green
- **Date:** November 4, 2024
- **Format:** In-class exam, completed individually
- **Permitted materials:** A single two-sided sheet of notes (self-prepared only); no devices
- **Total points:** 100

---

## Problem 1: True, False or Unknown (25 pts)

Mark each question T / F / U. No explanation required, but you may provide one.

### Q1.

If a hash function H is collision-resistant, then a Merkle tree built using H is also collision-resistant.

**Concepts tested:** Collision resistance as a security property; Merkle tree construction and its security reduction to the underlying hash function.

---

### Q2.

In Bitcoin, every single `scriptPubKey` script must include a digital signature verification opcode.

**Concepts tested:** Bitcoin scripting system; `scriptPubKey` / `scriptSig` design; non-standard script types (e.g., multisig, P2SH, OP_RETURN, hash-lock scripts).

---

### Q3.

Assume that the Bitcoin hash function behaves like a random oracle (random function). Consider a miner that has been unsuccessfully mining on a block header for 9.5 minutes. A new transaction arrives, and the miner wishes to include this transaction into the block. Assume that the mining hardware does not slow down if the miner changes the block hash it is mining on. The miner should *not* include the new transaction, as the change will waste previous effort.

**Concepts tested:** Memoryless property of the Poisson/geometric mining process; random oracle model; sunk-cost reasoning vs. expected-value reasoning in PoW mining.

---

### Q4.

Transactions in the Ethereum "mempool" are validated by executing them against the most recent block in the consensus blockchain, before they are included into a block by a miner/validator.

**Concepts tested:** Ethereum mempool mechanics; how pending transactions are validated; state-dependent execution and the role of the current chain tip.

---

### Q5.

The selfish mining attack requires the attacker to hold 51% of the network hashpower.

**Concepts tested:** Selfish mining attack; threshold hashpower required for profitability; distinction between 51% attacks and sub-majority strategic attacks.

---

### Q6.

Ethereum smart contracts can hold secret variables such as digital signing keys.

**Concepts tested:** Ethereum state transparency; on-chain storage visibility; why all contract storage is publicly readable even if declared `private` in Solidity.

---

### Q7.

Miner Extractable Value (MEV) can exploit trading transactions (e.g., on an AMM) by placing chosen transactions before *and after* a target transaction.

**Concepts tested:** MEV mechanics; sandwich attacks; front-running and back-running on AMMs.

---

### Q8.

An optimistic rollup requires some form of *data availability* so that volunteers (validators) can see all transactions executed by the rollup.

**Concepts tested:** Optimistic rollup architecture; fraud proof requirements; data availability problem; role of validators/challengers.

---

### Q9.

A privacy system such as Tornado Cash (discussed in class) must keep track of all "nullifiers" added to the system.

**Concepts tested:** Tornado Cash / ZK mixer design; nullifier sets and their role in preventing double-withdrawals; on-chain state requirements for privacy protocols.

---

### Q10.

Ethereum initialization code (used in constructors) is not included in the hash of a contract bytecode returned by the opcode `EXTCODEHASH`.

**Concepts tested:** EVM contract deployment lifecycle; difference between initcode and deployed runtime bytecode; `EXTCODEHASH` opcode semantics.

---

## Problem 2: Medium Answers (40 pts)

### 2.1 Computing Smart Contract Addresses

Compare and contrast two options for creating smart contract addresses in Ethereum. Explain the pros and cons of each approach, and which is better.

**(a)** Let's say we compute a new Ethereum contract address as:

```
contract_address ← SHA3(sender_address ∥ code)
```

at creation time, where `sender_address` is the wallet address of the user who issues the creation transaction, `code` is the contract EVM bytecode, and `∥` means concatenation of strings.

**(b)** Let's say we compute a new Ethereum contract address as:

```
contract_address ← SHA3(sender_address ∥ nonce)
```

at creation time, where `nonce` is a nonce enforced by the Ethereum network. **Note:** Explain what conditions you'd need the network to enforce on `nonce`.

**Concepts tested:** Ethereum contract address derivation (`CREATE` vs `CREATE2`); collision resistance and address uniqueness guarantees; nonce enforcement and replay protection; deterministic address pre-computation; trade-offs between code-based and nonce-based addressing; counterfactual instantiation.

---

### 2.2 MEV

Imagine that you wish to stop Miner Extractable Value (MEV) behavior on a network such as Ethereum. MEV involves miners/validators re-ordering transactions and adding new transactions to Ethereum blocks in order to extract value from e.g., trading smart contracts.

One proposed improvement to Ethereum-like networks is to require each transaction sender to perform their transactions in two steps. In a first *commit* step, the sender will send a hash of their transaction to the network, where it must be included in a block. In a second step, the sender will send the actual transaction to the network. The transaction can only be included in a block if its hash was included in a previous block.

Explain how this might or might not stop MEV attacks.

**Concepts tested:** MEV and transaction ordering attacks; commit-reveal schemes as a countermeasure; limitations of commit-reveal (validator still controls ordering of reveal-phase transactions; timing attacks; censorship); front-running vs. sandwich attack distinctions; game-theoretic analysis of protocol mitigations.

---

### 2.3 Tornado Cash

In the privacy system we discussed in class (modeling Tornado Cash) we described two protocols.

A `Deposit` protocol deposited funds into a smart contract, along with a "note commitment" of the form:

```
h = H(sk1 ∥ sk2)
```

where `sk1`, `sk2` were two secret strings chosen by the depositor. The smart contract would record all note commitments it received in a list.

To reclaim the same amount of funds, the user would execute a `Withdraw` protocol that would send the smart contract a "nullifier" `sk'2` along with a zero-knowledge proof of what statement? (You can write the statement in English, you do not need to provide a program.) Explain why the protocol worked (from a privacy and financial soundness perspective.)

**Concepts tested:** Tornado Cash / ZK mixer protocol design; zero-knowledge proof statements and what they prove; nullifiers and double-spend prevention; commitment schemes; privacy guarantees (unlinkability of deposit and withdrawal); soundness (can't withdraw without a valid deposit); how ZK proofs enable privacy without revealing the link between depositor and withdrawer.

---

## Problem 3: Solidity Stuff (35 pts)

You are developing a financial platform to support Web3 gaming. Your system has three contracts: `GameToken`, `GameTokenManager`, and `GameTokenRegistry`. Each `GameToken` represents a token for a specific game, and there can be many of them. There is only one canonical instance of each of the Manager and Registry contracts. The requirements are as follows:

1. Game developers are expected to create a new `GameToken` instance themselves, and register it into the single instance of `GameTokenRegistry`.
2. All tokens should have the same total supply of 89457938388334834845739534 units.
3. When a new token is created and registered, the `GameTokenManager` contract should be the initial owner of all newly-created funds.
4. Each time some user calls the `transfer()` method of `GameToken`, the `GameTokenManager` contract must approve the transfer, or else it will abort.
5. Aside from blocking transactions, bugs in `GameTokenManager` should not put user-owned funds at any risk.

Your Solidity developers have produced the following code for `GameToken` and `GameTokenRegistry`. Does it satisfy these requirements? List any flaws or even potential concerns. (We are not giving code for `GameTokenManager`, but you can assume that any methods we reference below exist and are called properly.)

```solidity
contract GameToken is IERC20 { // ERC20 interface
    // hardcoded address of the GameTokenManager contract
    address immutable _gameManager =
        0x74Cef96B8de1531a94613a6B1d53BE2BBEF974ff;

    ... // standard ERC20 variables such as totalSupply, balanceOf[]

    // Constructor
    constructor() {
        totalSupply = 89457938388334834845739534; // A fixed initial supply
        // All tokens initially owned by game manager
        balanceOf[_gameManager] = totalSupply;
    }

    function transfer(address recipient, uint256 amount)
        external
        returns (bool)
    {
        GameTokenManager manager = GameTokenManager(_gameManager);
        balanceOf[recipient] += amount;
        // Make sure the game manager (contract) approves this!
        require (manager.approveTransfer(msg.sender, amount, recipient) == true);
        balanceOf[msg.sender] -= amount;
        return true;
    }

    ... // other methods omitted
}

contract GameTokenRegistry {
    // hardcoded hash of GameToken contract bytecode
    bytes32 _knownTokenContractHash =
        0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470;

    mapping(address => uint256) private _registeredContracts;
    ...

    // Allow external callers to add a new GameToken contract to the registry.
    // We must check that it's really a GameToken, using EXTCODEHASH.
    function registerNewToken(GameToken newToken) external {
        // We want to be sure this contract truly is a GameToken, so we'll
        // check its code hash
        bytes32 codeHash;
        assembly { codeHash := extcodehash(address(newToken)) }
        require (codeHash == _knownTokenContractHash);
        _registeredContracts[address(newToken)] = 1; // add to registry
    }
}
```

**Concepts tested:** Solidity security vulnerabilities; reentrancy attacks (checks-effects-interactions pattern violation); EVM opcode behavior (`EXTCODEHASH`); the well-known hash value `0xc5d246...a470` (keccak256 of empty string — returned for EOAs and non-existent accounts); hardcoded contract addresses and upgrade risk; `immutable` vs. constructor-set addresses; order-of-operations bugs in token transfer logic; what `EXTCODEHASH` returns vs. what the registry intends to verify; distinction between initcode and deployed bytecode.

---

## Testing Patterns

- **T/F/U format is a trap, not a gift.** The "Unknown" option signals that Green deliberately includes questions where the correct answer requires careful reasoning about edge cases or security assumptions — not just recall. Watch for statements that sound mostly true but hinge on a subtle qualifier.

- **Random oracle model appears explicitly.** Green uses the random oracle framing to probe whether students understand memorylessness in PoW mining (Q3). Expect this model to recur in questions about hash functions.

- **Security properties over mechanisms.** Questions test whether you understand *why* something is secure (e.g., nullifiers prevent double-spend, collision resistance implies Merkle tree integrity), not just *what* the mechanism is.

- **Protocol design and trade-offs, not just description.** Problem 2 asks you to compare schemes, identify which is better, and explain the conditions needed — Green expects nuanced cost-benefit reasoning, not a one-sided answer.

- **Solidity code review is a core skill.** Problem 3 presents working-looking code with real bugs. Green expects you to identify: (1) ordering bugs (reentrancy / checks-effects-interactions), (2) misuse of EVM opcodes, (3) misplaced trust in bytecode verification. Reading code critically under exam pressure is tested directly.

- **ZK proofs tested at the conceptual level.** You are not asked to write circuits or proofs — you are asked to articulate *what statement* a proof proves and *why* that statement achieves the desired security property. Precision in language matters.

- **MEV questions reward systems thinking.** The commit-reveal MEV question is not a gimme — Green expects you to identify both how the scheme helps *and* its residual vulnerabilities. Partial credit likely depends on covering both sides.

- **Known hash values as a clue.** The `_knownTokenContractHash` in Problem 3 is `0xc5d246...a470`, which is the keccak256 of the empty byte string. This is a specific, testable fact about EVM behavior that changes the entire analysis of the registry's security check.

- **Point distribution signals depth expected:** True/False (25 pts, 10 questions = 2.5 pts each), Medium answers (40 pts across 3 questions), Solidity (35 pts, one question). Allocate time accordingly — Problems 2 and 3 require written explanations worth substantially more per item.
