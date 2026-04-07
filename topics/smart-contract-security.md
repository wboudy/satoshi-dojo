---
title: "Smart Contract Security"
tags: [ethereum, security, smart-contracts]
confidence: agent-researched
related: [reentrancy, extcodehash, ethereum-execution-model, proxy-contracts]
prereqs: [ethereum-execution-model]
week: 8
---

# Smart Contract Security

## Core Idea
Smart contracts are immutable once deployed and often hold significant value, making security vulnerabilities catastrophic and unrecoverable without pre-planned upgrade mechanisms. The attack surface spans arithmetic errors, access control failures, front-running, and subtle cross-contract call hazards. Understanding the vulnerability classes is a prerequisite to writing defensible code.

## How It Works
This is a hub file. Each major vulnerability class has its own detailed note. The sections below survey the landscape and link out.

**Integer Overflow and Underflow**
Before Solidity 0.8, arithmetic operations on `uint` types would silently wrap around. Adding 1 to `uint256` max value wraps to 0; subtracting 1 from 0 wraps to the max value. Protocols that did not use SafeMath were exploitable — the Truebit exploit extracted approximately $26M through arithmetic wrapping. Since Solidity 0.8, overflow and underflow revert by default. Legacy contracts compiled under 0.8 are still at risk.

**Access Control Issues**
Functions that modify critical state (withdraw, upgrade, mint) must restrict who can call them. Missing `onlyOwner` modifiers, uninitialized ownership variables, or publicly accessible initializers are a recurring class of bugs. Delegatecall-based [[proxy-contracts]] introduce additional access control complexity: the proxy and the implementation must agree on who the admin is.

**Front-Running**
The [[ethereum-execution-model]] mempool is public. An attacker watching pending transactions can submit their own transaction with a higher gas price to get it included first. This is relevant for DEX trades (sandwich attacks), commit-reveal schemes, and any first-come-first-served mechanism. Mitigations include commit-reveal patterns, slippage limits, and private mempools.

**Re-Entrancy**
See [[reentrancy]] for the full treatment. The short version: if a contract makes an external call before updating its own state, the called contract can call back in and observe stale state. The DAO hack (2016, $60M) is the canonical example.

**Bytecode Verification Pitfalls**
See [[extcodehash]] for the details on how EXTCODEHASH behaves differently during contract construction versus after deployment. This creates a window where an address can pass a code-hash check while its eventual runtime code is unknown.

**Check-Effects-Interactions Pattern**
The general defensive principle underlying most call-safety rules:
1. **Check** — validate all preconditions (balances, permissions, inputs).
2. **Effects** — update all internal state.
3. **Interact** — make external calls last.

This ordering ensures that even if an external call triggers a callback, the contract's state is already updated to reflect the completed operation, removing the window for re-entrancy and stale-state exploits.

## Example
A vulnerable withdraw function does: check balance, send ETH, update balance. The fix using Check-Effects-Interactions: check balance, update balance to zero, then send ETH.

## Key Takeaways
- Integer overflow/underflow: automatic in Solidity < 0.8, built-in checks in >= 0.8.
- Access control: every privileged function must have explicit caller restrictions.
- Front-running: mempool is public; design around it or use commit-reveal.
- Re-entrancy: update state before making external calls. See [[reentrancy]].
- Bytecode checks during construction are unreliable. See [[extcodehash]].
- Check-Effects-Interactions is the foundational defensive coding pattern.
