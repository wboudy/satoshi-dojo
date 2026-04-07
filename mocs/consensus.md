# Consensus

How distributed networks of untrusted nodes agree on a single truth — covering the core problem, the Sybil threat, the two dominant mechanisms, classical BFT, and the attacks that stress-test them.

## Topics

- [[distributed-consensus]] — the formal problem of getting nodes to agree on a value despite failures and Byzantine actors, and why it's hard
- [[sybil-attacks]] — how an adversary floods a network with fake identities to gain disproportionate influence, and why identity alone can't solve it
- [[proof-of-work]] — a consensus mechanism that anchors voting power to computational expenditure, making Sybil attacks costly
- [[proof-of-stake]] — a consensus mechanism that anchors voting power to locked capital rather than electricity, enabling slashing as a punishment mechanism
- [[bft-consensus]] — classical Byzantine fault-tolerant protocols (PBFT and kin) that tolerate up to 1/3 malicious nodes in permissioned settings
- [[selfish-mining]] — a strategic attack where a miner withholds found blocks to waste honest miners' work and gain a disproportionate share of rewards
- [[51-percent-attack]] — how a majority hash-power holder can rewrite recent history, enabling double-spends and blocking transactions
- [[fork-resolution]] — how competing valid chain tips are resolved under longest-chain and GHOST rules, and what happens during temporary splits
