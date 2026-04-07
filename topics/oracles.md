---
title: "Oracles and Off-Chain Data"
tags: [ethereum, defi]
confidence: agent-researched
related: [smart-contracts-overview, amms, ethereum-execution-model]
prereqs: [smart-contracts-overview]
week: 7
---

# Oracles and Off-Chain Data

## Core Idea
[[smart-contracts-overview]] execute entirely on-chain and have no native ability to reach outside the blockchain for external information. Oracles are services that bridge this gap by feeding real-world data — prices, event outcomes, weather readings — into smart contracts. The fundamental tension is that relying on any single oracle reintroduces centralization and trust, undermining the trustless guarantees that make blockchains valuable in the first place.

## How It Works
**The oracle problem** is essentially a trust problem. A smart contract can enforce rules perfectly once it has data, but it cannot verify whether the data fed to it is accurate or tampered with. If an oracle is compromised, manipulated, or simply wrong, every contract depending on it executes based on bad information — with irreversible on-chain consequences. This is why oracle design is one of the hardest unsolved problems in blockchain architecture.

**Price feed oracles** are the most common oracle type in production. Chainlink's decentralized oracle network aggregates price data from multiple independent node operators, each pulling from separate data sources, then takes a median or weighted average before writing to the [[ethereum-execution-model]]. Distributing the data sourcing across many nodes makes manipulation significantly more expensive, though it does not eliminate the risk entirely. Price oracles are critical infrastructure for [[amms]], lending protocols, and any DeFi derivative that needs to know the value of an asset.

**Prediction markets** like Polymarket take a different approach: they use oracles to resolve outcome tokens after a real-world event concludes. Users buy shares representing "yes" or "no" on a question, and when the event resolves the oracle reports the result, collapsing one side to zero and the other to full value. The integrity of the entire market rests on the oracle's honesty and accuracy at resolution time.

**Tokenizing real-world assets (RWAs)** — real estate, commodities, treasury bills — pushes oracle requirements even further. A token representing a share of a building or a gold bar needs an oracle not just for price but for legal status, custody confirmation, and regulatory standing. This layering of off-chain dependencies introduces custody risk (who holds the physical asset?) and regulatory risk (do token holders have enforceable legal claims?), challenges that go well beyond what cryptographic proofs can solve. RWA tokenization forces a reckoning with the limits of "trustless" systems when the underlying asset lives in the physical world.

**Mitigation approaches** include decentralized oracle networks (many nodes, cryptoeconomic incentives to report honestly), commit-reveal schemes (reporters lock in answers before seeing others'), and optimistic oracles (anyone can dispute a result within a challenge window). None of these fully eliminates trust — they redistribute it and raise the cost of dishonesty.

## Key Takeaways
- Smart contracts are deterministic and sandboxed — they cannot natively fetch any data from outside the chain
- The oracle problem: any external data feed is a trust assumption that can undermine a contract's security guarantees
- Chainlink-style decentralized oracle networks reduce single points of failure by aggregating many independent reporters
- Prediction markets depend entirely on oracles for final settlement — oracle failure means market failure
- Real-world asset tokenization amplifies oracle complexity with custody, legal, and regulatory dependencies that cryptography alone cannot resolve
