---
title: "Distributed Consensus"
tags: [consensus]
confidence: agent-researched
related: [sybil-attacks, proof-of-work, bft-consensus]
prereqs: []
week: 1
---

# Distributed Consensus

## Core Idea
Distributed consensus is the problem of getting a network of nodes to agree on a single value, even when some nodes may fail or lie. Formally, all honest nodes must terminate and output the same value, and that value must have been proposed by an honest node. This property is what allows a decentralized system to behave like a single reliable computer.

## How It Works
The classic formulation comes from the distributed systems literature. A consensus protocol must satisfy three properties: **agreement** (no two honest nodes decide differently), **validity** (the decided value was actually proposed), and **termination** (every honest node eventually decides).

The **PSL theorem** (Pease, Shostak, Lamport) places hard limits on what is achievable. To tolerate f Byzantine (arbitrarily malicious) nodes, you need at least 3f+1 total nodes — meaning more than two-thirds of participants must be honest. This result applies directly to [[bft-consensus]] protocols that use explicit voting rounds.

The **FLP impossibility result** (Fischer, Lynch, Paterson, 1985) shows that no deterministic consensus protocol can guarantee termination in an asynchronous network if even one node can fail silently. This isn't a bug — it is a mathematical proof. The key insight is that in a fully asynchronous model, a slow node and a dead node are indistinguishable.

In practice, systems escape FLP by making **synchrony assumptions**: either assuming a known upper bound on message delay (synchronous model), or using randomization and timeouts to break the impossibility. [[proof-of-work]] takes a different route entirely — instead of voting, nodes race to solve a puzzle, and the longest chain encodes the winning proposal.

**ScroogeCoin** is a pedagogical example used to illustrate why centralized consensus is simple but undesirable: one trusted party (Scrooge) signs off on every transaction. The system works perfectly as long as Scrooge is honest, but the entire security model collapses the moment he isn't. This motivates why [[sybil-attacks]] and decentralized alternatives are worth the complexity.

Understanding synchrony models is foundational: a protocol safe under synchrony assumptions can fail catastrophically if the network is slower than expected, which is why real deployments like [[proof-of-stake]] chains carefully tune their timeout parameters.

## Example
Imagine five generals surrounding a city who must all attack at the same moment or all retreat — a split decision means disaster. If one general is a traitor sending conflicting orders, the others must still reach agreement. With 5 generals and 1 traitor (f=1), the PSL theorem says you need at least 3(1)+1 = 4 honest generals, so 5 total is barely sufficient.

## Key Takeaways
- Consensus requires agreement, validity, and termination
- FLP impossibility: no deterministic consensus in async networks with even one faulty node
- PSL theorem: need 3f+1 nodes to tolerate f Byzantine failures
- Synchrony assumptions are the practical escape hatch from FLP
- ScroogeCoin shows centralized consensus is easy but introduces a single point of trust failure

## Common Misconceptions
"Longest chain = consensus" is an oversimplification. Bitcoin's Nakamoto consensus achieves probabilistic agreement over time, not the deterministic finality that classical BFT protocols provide. They solve different variants of the consensus problem under different network assumptions.
