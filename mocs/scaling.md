# Scaling

The constraints on blockchain throughput and the layered strategies for overcoming them — from the fundamental trilemma framing, through L1 and L2 approaches, to the two dominant rollup designs.

## Topics

- [[blockchain-trilemma]] — the claim that decentralization, security, and scalability cannot all be maximized simultaneously, and why naive throughput increases carry hidden costs
- [[scaling-overview]] — the landscape of L1 and L2 scaling strategies: larger blocks, sharding, state channels, and rollups, and the tradeoffs each makes
- [[optimistic-rollups]] — L2s that post transaction data to L1 and assume correctness by default, relying on a fraud-proof challenge window to catch invalid state transitions
- [[zk-rollups]] — L2s that post a cryptographic validity proof alongside compressed transaction data, enabling immediate finality without a challenge period
