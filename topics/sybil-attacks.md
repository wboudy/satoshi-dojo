---
title: "Sybil Attacks"
tags: [consensus, security]
confidence: agent-researched
related: [distributed-consensus, proof-of-work]
prereqs: [distributed-consensus]
week: 1
---

# Sybil Attacks

## Core Idea
A Sybil attack occurs when an adversary creates a large number of fake identities to gain disproportionate influence over a network. The name comes from a 1973 book about a patient with multiple personality disorder. In distributed systems, if identities are free to create, an attacker can manufacture as many "voters" as needed to dominate any majority-based protocol.

## How It Works
Classical [[distributed-consensus]] protocols like PBFT assume a fixed, known set of participants. You can reason about the fraction of Byzantine nodes because you know who is in the network. Open, permissionless networks like Bitcoin have no such luxury — anyone can join, and you cannot verify that 1000 nodes aren't all controlled by the same person.

If consensus were based purely on a one-node-one-vote rule in an open network, the protocol would be immediately exploitable. An adversary with a single laptop can spin up thousands of identities in seconds. The 2/3 honest majority required by the PSL theorem becomes meaningless when identities are free, because the attacker can always create enough fake nodes to break the threshold.

This is why identity-based consensus is considered fundamentally broken for open networks. The problem is not Byzantine fault tolerance per se — it is that you cannot bound the number of identities an adversary controls when identity creation has zero cost.

[[proof-of-work]] is Bitcoin's answer to Sybil resistance. Instead of counting identities, the protocol counts computational work. Creating a fake identity costs nothing, but performing a hash computation costs real electricity and hardware. An attacker who controls 1000 fake nodes but only 1% of the network's total hash power still only controls 1% of the vote. You cannot fake computational work — each hash attempt is independently verifiable and requires genuine resource expenditure.

This shift from identity-counting to work-counting is what allows Bitcoin to sidestep the classical impossibility results that plague identity-based protocols. [[sybil-attacks]] do not disappear — an attacker can still create thousands of nodes — but those nodes carry no additional weight in the consensus mechanism. The attacker's influence is bounded by their hash power, not their node count.

The broader lesson extends to any resource-based Sybil resistance scheme: the resource must be scarce, verifiable, and not freely transferable. [[proof-of-stake]] uses staked capital as the resource, achieving similar Sybil resistance properties through economic rather than computational means.

## Example
Imagine an election where anyone can register and vote as many times as they want. A single motivated actor can register 10,000 fake voters and control the outcome. Now imagine the election is replaced by a competition: whoever solves the hardest math puzzle gets to propose the next decision. Registering fake identities does nothing — you still need to actually solve the puzzle, and solving it faster requires real computing hardware.

## Key Takeaways
- Sybil attacks exploit free identity creation to dominate majority-based voting
- Open networks cannot bound the number of identities an adversary controls
- Identity-based consensus is broken for permissionless systems
- Proof-of-work ties influence to real computational resources, not identity count
- The resource used for Sybil resistance must be scarce, verifiable, and non-transferable for free

## Common Misconceptions
Running more nodes does not increase your influence in Bitcoin. A miner with one node and 30% of the hash power has more consensus influence than an operator with 1000 nodes and 0.1% of hash power. Node count and consensus power are decoupled by design.
