---
title: "Miner/Maximal Extractable Value"
tags: [defi, ethereum, security]
confidence: agent-researched
related: [amms, ethereum-execution-model, commitment-schemes, smart-contract-security]
prereqs: [ethereum-execution-model, amms]
week: 7
---

# Miner/Maximal Extractable Value

## Core Idea
MEV (originally "Miner Extractable Value," now "Maximal Extractable Value") refers to profit that can be extracted by whoever controls transaction ordering within a block. Validators and block builders can reorder, insert, or censor transactions — and that power has real monetary value. MEV is not a bug or an exploit in isolation; it is a structural property of public mempools and sequential execution on the [[ethereum-execution-model]].

## How It Works
Every pending transaction sits in the public mempool before inclusion. Anyone — including validators and specialized bots — can see the full contents of pending transactions. This transparency creates several extraction opportunities.

**Front-running** is the simplest form: a bot sees a profitable pending transaction, copies or preempts it, and submits its own transaction with a higher gas price to get included first. Validators receive the higher fee and the bot captures the profit.

**Sandwich attacks** are the canonical MEV attack on [[AMMs]]. The attacker:
1. Spots a large pending swap (victim buying token Y).
2. Front-runs with their own buy of token Y, pushing the price up.
3. The victim's trade executes at the now-worse price.
4. The attacker back-runs with a sell of token Y at the inflated price for profit.

The victim receives fewer tokens than expected; the attacker pockets the difference. The attack is only profitable because [[smart-contracts-overview]] execute deterministically and the price impact of the victim's trade is predictable from the mempool.

### Flash Loans
Flash loans let anyone borrow an arbitrarily large amount of tokens from a lending protocol with zero collateral — provided the loan is repaid within the same transaction. If the repayment condition is not met, the entire transaction reverts atomically, as though it never happened. This atomicity is enforced at the [[ethereum-execution-model]] level.

Flash loans dramatically lower the capital barrier for MEV strategies. An attacker with no funds can borrow millions, execute an arbitrage or manipulation across multiple protocols, repay the loan plus fees, and keep the profit — all in one transaction. They are also used legitimately for self-liquidations, collateral swaps, and arbitrage between [[AMMs]].

### MEV Mitigation: Commit-Reveal
One mitigation is the **commit-reveal scheme**. Users first submit a commitment — a hash of their intended transaction — without revealing its contents. In a later block, they reveal the actual transaction. Because the mempool only sees an opaque hash during the commit phase, front-runners cannot extract the information needed to exploit it.

The scheme maps directly to [[commitment-schemes]]: `commitment = hash(tx || nonce)`. Reveal fails if the preimage does not match. This was tested on the practice midterm (Problem 2.2). The tradeoff is latency — two transactions are required instead of one — and it does not prevent all MEV (e.g., the revealed transaction can still be sandwiched unless further protections are added).

Other mitigations include private mempools (e.g., Flashbots Protect), batch auctions, and threshold encryption of the mempool.

## Key Takeaways
- MEV arises because validators control transaction ordering and the mempool is public.
- Sandwich attacks exploit large AMM trades by front- and back-running them.
- Flash loans enable capital-free MEV but also legitimate DeFi operations.
- Commit-reveal hides transaction intent from the mempool, blocking front-running.
- MEV is a systemic issue; eliminating it entirely requires changing mempool transparency or ordering rules.

## Common Misconceptions
- **"Only validators extract MEV."** Specialized bots (searchers) identify opportunities and pay validators for favorable ordering via bribes (priority fees or direct payments through systems like Flashbots).
- **"Flash loans are inherently malicious."** They are a neutral primitive; the attack is in how they are used, not in the mechanism itself.
