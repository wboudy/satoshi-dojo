---
title: "Selfish Mining"
tags: [consensus, security, bitcoin]
confidence: agent-researched
related: [proof-of-work, 51-percent-attack, fork-resolution]
prereqs: [proof-of-work]
week: 4
---

# Selfish Mining

## Core Idea
Selfish mining is an attack strategy in which a miner finds a block but withholds it from the network instead of immediately broadcasting. By building a private chain ahead of the public chain and releasing blocks at strategic moments, the attacker wastes honest miners' work and earns a disproportionate share of block rewards. Critically, this attack is profitable at approximately 33% hash power — well below the 50% threshold many assume is required for meaningful attacks.

## How It Works
Under the honest mining protocol, every miner immediately broadcasts each block they find. The network converges on one chain, and everyone's hash power is fully productive. Selfish mining exploits [[fork-resolution]] mechanics to undermine this efficiency.

The selfish miner's strategy works as follows:
1. Find a block and keep it secret, building a private chain of lead = 1.
2. If the honest network finds the next block first, immediately release the withheld block to create a tie. Due to network propagation advantages (the selfish miner can flood the network faster), they win some of these races.
3. If the selfish miner finds a second block first (lead = 2), they now have a two-block private lead. They can afford to wait — when honest miners find a block, the selfish miner releases their two-block chain, which will always win under the [[proof-of-work]] heaviest-chain rule.
4. If the lead grows larger, the strategy becomes even safer.

The game-theoretic payoff was formalized by Eyal and Sirer (2013). With α fraction of total hash power and γ fraction of the honest network's mining power the selfish miner can reach with a tie-breaking broadcast, the selfish miner's revenue fraction exceeds α when:

`α > (1 - γ) / (3 - 2γ)`

With γ = 0 (worst case for attacker), this threshold is approximately 33%. With γ = 0.5 (attacker reaches half the honest network first), the threshold drops to 25%. A cartel with a third of Bitcoin's hash power can be systematically more profitable than honest miners — making selfish mining a rational strategy under game-theoretic analysis.

The real damage is not just to the attacker's competitors. By forcing forks and wasting honest miners' computational work, selfish mining **reduces the network's effective security**. The total hash power dedicated to extending the canonical chain is lower than the nominal figure, meaning the cost of a [[51-percent-attack]] is also effectively reduced.

Unlike a 51% attack, selfish mining does not require the attacker to outpace the entire network — only to maintain a statistical edge long enough for the strategy to pay off. Small consistent leads are sufficient. The attack is stealthy: from the outside, it looks like a series of natural forks.

## Example
Two runners are racing. Honest runner always announces their position. Selfish runner secretly runs ahead, then waits. When honest runner is about to reach the same mile marker, selfish runner sprints past the checkpoint and announces their position. The honest runner's effort reaching that checkpoint is wasted — they were so close to winning, but the selfish runner's hidden lead beats them. Do this systematically and the selfish runner earns more medals per unit of effort than their fraction of total running speed would predict.

## Key Takeaways
- Selfish mining withholds blocks to create a private lead, releasing them strategically
- Profitable at approximately 33% hash power (not 50%) under pessimistic assumptions
- Exploits fork resolution — honest miners' work on a block is wasted when the selfish chain is released
- Reduces the network's effective security by increasing the frequency of orphaned blocks
- The attack is stealthy and does not require outright majority control

## Common Misconceptions
Selfish mining is not the same as a 51% attack. A selfish miner with 33% hash power cannot rewrite history or double-spend; they can only earn more than their fair share of block rewards. The two attacks have different goals, different thresholds, and different impacts on the network.
