# Privacy

The theory and practice of financial privacy on public blockchains — from the foundational concepts of anonymity and pseudonymity, through historical and current mixing techniques, to the cryptographic primitives that make privacy-preserving systems possible.

## Topics

- [[privacy-fundamentals]] — the distinction between pseudonymity and anonymity, why on-chain pseudonymity is fragile, and the privacy threat model
- [[chaum-ecash]] — David Chaum's blind signature scheme, the first cryptographically anonymous digital cash and a conceptual ancestor of modern privacy systems
- [[chain-analysis]] — how blockchain forensics firms de-anonymize users by clustering addresses and exploiting patterns in the public transaction graph
- [[mixers-and-tumblers]] — services that pool and shuffle coins to break the transaction graph link between sender and receiver
- [[tornado-cash]] — a decentralized Ethereum mixer using ZK-SNARK proofs and commitments to sever the deposit-withdrawal link without a trusted operator
- [[nullifiers]] — one-use cryptographic tokens derived from secrets that prevent double-spending in privacy-preserving systems without revealing which note was spent
- [[monero]] — a privacy-by-default cryptocurrency using ring signatures, stealth addresses, and RingCT to hide sender, receiver, and amount in every transaction
