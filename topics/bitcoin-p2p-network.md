---
title: "Bitcoin P2P Network"
tags: [bitcoin, networking]
confidence: agent-researched
related: [bitcoin-block-structure, distributed-consensus, fork-resolution]
prereqs: [distributed-consensus]
week: 4
---

# Bitcoin P2P Network

## Core Idea
Bitcoin operates on an ad-hoc peer-to-peer network with no central servers, no fixed topology, and no authority. Nodes discover each other organically, form TCP connections, and propagate transactions and blocks by flooding them to all connected peers. Every node independently validates everything it receives.

## How It Works
When a node first joins, it contacts a small set of seed nodes (hardcoded DNS seeds) to get an initial list of peers. From there, nodes exchange `getaddr` / `addr` messages to discover additional peers. Connections are outbound and inbound TCP connections maintained as long as both sides stay responsive. The resulting topology is random — there is no guaranteed structure, no ring, no tree, no designated relay hierarchy.

**Transaction propagation** uses a flooding (gossip) protocol. When a node receives a valid transaction, it relays it to all of its peers. Each peer validates it and re-relays to theirs. Within seconds, a well-connected transaction reaches virtually the entire network. Nodes deduplicate by tracking which transactions they have already seen to avoid re-relaying the same data endlessly.

**Block propagation** follows the same flood mechanism. A miner who solves [[proof-of-work]] broadcasts the new block to its peers; they validate it against the full [[bitcoin-block-structure]] rules (correct PoW, valid transactions, correct Merkle root, etc.) and forward it onward. Validation before forwarding is important: nodes do not relay invalid blocks, so the network self-filters garbage.

Because the topology is unstructured and propagation is probabilistic, two miners can solve valid blocks at nearly the same time. Both blocks propagate across different parts of the network, creating a temporary fork. [[fork-resolution]] (the longest-chain rule) resolves this: nodes switch to whichever branch accumulates more work. This is why [[distributed-consensus]] in Bitcoin is eventually consistent rather than instant.

Full nodes validate independently. There is no trusted relay, no certificate authority, and no operator who can censor transactions at the network layer. An attacker would need to eclipse a node (surround it with malicious peers controlling all its connections) to filter what it sees — a non-trivial attack on a well-connected node.

## Example
Imagine a rumor spreading at a party: person A tells B and C, B tells D and E, C tells D and F. D hears it twice but only repeats it once. Within a few hops everyone has heard it. Bitcoin transaction propagation works identically — replace "person" with "node" and "rumor" with "transaction."

## Key Takeaways
- The network is ad-hoc P2P with random topology; no central servers exist.
- Node discovery uses `getaddr`/`addr` messages and hardcoded DNS seeds.
- Both transactions and blocks propagate via flooding to all connected peers.
- Every node validates before forwarding — invalid data does not propagate.
- The unstructured topology enables temporary forks, resolved by the longest-chain rule.

## Common Misconceptions
- "P2P means the network is perfectly robust" — eclipse attacks can isolate individual nodes by controlling all their connections.
- "Blocks propagate instantly" — propagation takes real time; larger blocks take longer, increasing the chance of temporary forks.
