---
title: "Reentrancy"
tags: [ethereum, security, smart-contracts]
confidence: agent-researched
related: [smart-contract-security, ethereum-execution-model, smart-contracts-overview]
prereqs: [ethereum-execution-model]
week: 8
---

# Reentrancy

## Core Idea
A reentrancy attack occurs when a contract makes an external call to an untrusted address, and that address's code calls back into the original contract before the original function has finished executing — specifically, before the original contract's state has been updated to reflect the in-progress operation. The attacker can repeatedly drain funds or corrupt state by exploiting this window of stale data.

## How It Works
**The Attack Setup**
Consider a simple bank contract where users deposit ETH and can later withdraw it. The naive implementation looks like:

```solidity
// VULNERABLE — do not use
contract VulnerableBank {
    mapping(address => uint256) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() external {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "Nothing to withdraw");

        // BUG: ETH is sent BEFORE the balance is zeroed
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");

        balances[msg.sender] = 0;  // Too late — attacker re-entered before this line
    }
}
```

When `withdraw()` calls `msg.sender.call{value: amount}("")`, it transfers control to the recipient. If the recipient is a contract, its `receive()` or `fallback()` function runs. At that moment, `balances[msg.sender]` still holds the original amount (it has not been zeroed yet). The attacker's contract calls `withdraw()` again, passes the `require` check with the same balance, and receives another payment. This repeats until the victim contract is drained.

**Attacker Contract**

```solidity
contract Attacker {
    VulnerableBank public target;
    uint256 public attackAmount;

    constructor(address _target) {
        target = VulnerableBank(_target);
    }

    function attack() external payable {
        attackAmount = msg.value;
        target.deposit{value: msg.value}();
        target.withdraw();
    }

    // Called by VulnerableBank.withdraw() on every ETH transfer
    receive() external payable {
        if (address(target).balance >= attackAmount) {
            target.withdraw();  // Re-enter before balance is zeroed
        }
    }
}
```

The loop terminates only when the victim's ETH balance drops below the initial deposit amount, at which point `address(target).balance >= attackAmount` becomes false.

**The DAO Hack (2016)**
The most famous instance of reentrancy. The DAO (Decentralized Autonomous Organization) held over $150M in ETH. An attacker exploited a reentrancy vulnerability in the `splitDAO` function, draining roughly $60M (3.6M ETH at the time). The Ethereum community's response — a hard fork to recover the funds — caused the chain to split into Ethereum (ETH) and Ethereum Classic (ETC). This event permanently shaped how [[smart-contract-security]] is taught and practiced.

**Note on Atomicity**
[[ethereum-execution-model]] transactions are atomic — either all state changes commit or none do (if the transaction reverts). But atomicity does not protect against reentrancy. The reentrancy calls all happen within a single transaction; the outer `withdraw()` call and every nested re-entrant call are part of the same atomic transaction. Atomicity only means the final state is consistent — it says nothing about what intermediate state a re-entrant call observes.

**The Fix: Check-Effects-Interactions**
The canonical fix is to reorder operations so that state updates happen before external calls:

```solidity
// SAFE — Check-Effects-Interactions pattern
contract SafeBank {
    mapping(address => uint256) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() external {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "Nothing to withdraw");   // 1. Check

        balances[msg.sender] = 0;                     // 2. Effects (state updated FIRST)

        (bool success, ) = msg.sender.call{value: amount}("");  // 3. Interact
        require(success, "Transfer failed");
    }
}
```

Now if the attacker re-enters `withdraw()`, `balances[msg.sender]` is already 0, and the `require` reverts the nested call.

**Alternative: Reentrancy Guard (Mutex)**
A reentrancy guard is a lock that prevents a function from being called while it is already executing:

```solidity
contract ReentrancyGuarded {
    bool private locked;

    modifier noReentrant() {
        require(!locked, "Reentrant call");
        locked = true;
        _;
        locked = false;
    }

    function withdraw() external noReentrant {
        // ... same vulnerable ordering as before, but protected by the lock
    }
}
```

OpenZeppelin's `ReentrancyGuard` contract implements this pattern. The guard does not fix the underlying ordering problem — it just prevents re-entry at the function level. Check-Effects-Interactions is still the preferred approach because it is more general; the mutex approach can fail if there are multiple entry points that interact with the same state. See [[smart-contracts-overview]] for why inter-contract calls make these patterns essential.

## Example
The attack in three steps: (1) Attacker deposits 1 ETH. (2) Attacker calls withdraw — victim sends 1 ETH, triggering attacker's `receive()`. (3) `receive()` calls withdraw again, victim checks balance (still 1 ETH — not yet zeroed), sends another 1 ETH. Repeat until victim is drained.

## Key Takeaways
- Reentrancy exploits the window between an external call and a subsequent state update.
- The fix is Check-Effects-Interactions: validate, update state, then call external contracts.
- Reentrancy guards (mutex locks) are a valid secondary defense but are not a substitute for correct ordering.
- Ethereum transactions are atomic but NOT reentrance-safe — re-entrant calls happen within the same atomic transaction.
- The DAO hack (2016, ~$60M) is the defining historical example; it caused the ETH/ETC chain split.

## Common Misconceptions
- "My contract uses `transfer()` so it's safe" — `transfer()` forwards only 2300 gas, which was historically insufficient for re-entrancy, but this is a fragile assumption after EIP-1884 changed opcode costs. Do not rely on gas limits for security.
- "Atomicity prevents reentrancy" — atomicity means all-or-nothing commitment, not sequential isolation. Re-entrant calls see intermediate (pre-update) state within the same transaction.
