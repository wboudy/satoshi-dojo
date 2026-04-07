---
title: "EXTCODEHASH"
tags: [ethereum, security, smart-contracts]
confidence: agent-researched
related: [smart-contract-security, contract-address-computation, ethereum-execution-model]
prereqs: [ethereum-execution-model]
week: 8
---

# EXTCODEHASH

## Core Idea
The EVM opcode `EXTCODEHASH` returns the keccak256 hash of the deployed (runtime) bytecode at a given address. It is commonly used to verify that a contract at a given address matches an expected implementation. However, there is a critical caveat: the hash reflects only the runtime bytecode, not the constructor (initialization) code — and during a contract's own constructor execution, the runtime bytecode has not yet been stored, so the hash returned is the hash of empty bytes.

## How It Works
**What EXTCODEHASH Returns**
When you call `EXTCODEHASH(addr)`:
- If `addr` is an EOA (externally owned account): returns `keccak256("")` — the hash of empty data.
- If `addr` is a contract that has finished deploying: returns `keccak256(runtime_bytecode)`.
- If `addr` is a contract currently executing its constructor (mid-deployment): returns `keccak256("")` — same as an EOA, because the runtime bytecode has not been written to storage yet.

This is the critical distinction. The constructor code is initialization code — it runs once during deployment and is not stored on-chain afterward. Only the code that the constructor returns (the runtime bytecode) gets stored and is what `EXTCODEHASH` sees.

**The Security Pitfall**
A contract can exploit the constructor window to bypass `EXTCODEHASH`-based checks. Consider a registry that only allows EOAs to register (verified by checking that `EXTCODEHASH(msg.sender) == keccak256("")`):

```solidity
// Target registry — intended to only allow EOAs
contract Registry {
    mapping(address => bool) public registered;

    function register() external {
        // "Only allow EOAs (no deployed contract code)"
        require(
            msg.sender.codehash == keccak256(""),
            "Only EOAs allowed"
        );
        registered[msg.sender] = true;
    }
}
```

An attacker can bypass this check by calling `register()` from within their contract's constructor:

```solidity
contract Bypasser {
    constructor(address registry) {
        // During constructor execution, EXTCODEHASH of THIS address
        // returns keccak256("") — the registry thinks we are an EOA
        Registry(registry).register();
    }
}
```

When `Bypasser` is being deployed, its runtime code has not been committed to state yet. So when `Registry` checks `msg.sender.codehash`, it sees `keccak256("")` and grants access — even though `msg.sender` is a contract. After the constructor finishes, `Bypasser` exists as a fully deployed contract with real bytecode, holding a registry entry that was supposed to be EOA-only.

This was tested on the practice midterm (T/F Q10 and Problem 3 registry bypass).

**Relationship to CREATE2**
[[contract-address-computation]] via CREATE2 lets you know a contract's address before deployment. An attacker can pre-compute the address of a `Bypasser`-style contract, set it up as a trusted address in other systems, and then exploit the constructor window. The [[smart-contract-security]] implications compound: any check relying on `EXTCODEHASH` during deployment is potentially circumventable.

**Legitimate Uses**
Despite this pitfall, `EXTCODEHASH` is useful for verifying that a deployed proxy points to the correct implementation contract, or for checking that a contract at a known address has not been replaced (which is not possible without a selfdestruct+redeploy sequence, but worth auditing). The key is to use it only after deployment is confirmed, not as a gate during deployment or from within constructor-called functions.

See [[ethereum-execution-model]] for how the EVM separates initialization code execution from runtime bytecode storage.

## Example
T/F: "A contract calling `EXTCODEHASH` on another address mid-constructor will see the deploying contract's runtime code." Answer: False — it will see `keccak256("")` because the runtime bytecode is not stored until the constructor returns.

## Key Takeaways
- `EXTCODEHASH` returns the hash of stored runtime bytecode, not constructor/initialization code.
- During a contract's constructor, its own `EXTCODEHASH` returns `keccak256("")` — identical to an EOA.
- This allows contracts to masquerade as EOAs during deployment, bypassing `codehash == keccak256("")` checks.
- Do not use `EXTCODEHASH` as an EOA guard; use `tx.origin == msg.sender` with awareness of its own tradeoffs.
- Safe use of `EXTCODEHASH` is for post-deployment implementation verification, not deployment-time gating.

## Common Misconceptions
- "If `codehash == keccak256(\"\")` then the caller is definitely an EOA" — False. It could be a contract mid-constructor.
- "Constructor code is stored on-chain" — False. Only the runtime bytecode returned by the constructor is stored. The constructor itself executes once and is discarded.
