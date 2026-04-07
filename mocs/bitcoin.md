# Bitcoin

The full stack of Bitcoin — from how blocks and transactions are structured on-chain, to the scripting language that encodes spending conditions, the peer-to-peer network that propagates them, and the economic incentives that keep it all running.

## Topics

- [[bitcoin-block-structure]] — the anatomy of a block: header fields, the Merkle root, the nonce, and how each block cryptographically commits to all predecessors
- [[bitcoin-script]] — Bitcoin's intentionally limited stack-based scripting language that defines the conditions under which UTXOs can be spent
- [[bitcoin-transactions]] — the UTXO model, how inputs consume prior outputs, and how scripts lock and unlock coins
- [[bitcoin-p2p-network]] — the ad-hoc gossip network that discovers peers, propagates transactions, and relays blocks without any central coordination
- [[bitcoin-economics]] — the 21M cap, the halving schedule, block subsidies vs. fee revenue, and the long-run security budget problem
