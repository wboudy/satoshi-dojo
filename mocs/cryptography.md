# Cryptography

The mathematical foundations that secure blockchains — from the hard problems underlying key pairs and signatures, to the hash functions and commitment schemes that link blocks and enable privacy.

## Topics

- [[crypto-math-foundations]] — modular arithmetic, elliptic curves, and the hard problems (DLP, ECDLP) that make public-key cryptography secure
- [[hash-functions]] — one-way functions that map arbitrary inputs to fixed-length digests; the most fundamental primitive in blockchain design
- [[merkle-trees]] — binary trees of hashes that commit to a set of data with a single root, enabling efficient membership proofs
- [[hash-pointers]] — (pointer, hash) pairs that let you retrieve data and verify it hasn't changed, forming the backbone of the blockchain data structure
- [[commitment-schemes]] — cryptographic envelopes that bind a party to a hidden value, later opened to prove what was committed
- [[digital-signatures]] — private-key signing and public-key verification that proves ownership and authorization without sharing secrets
- [[public-key-cryptography]] — asymmetric encryption and key exchange that allows two parties to communicate securely without a pre-shared secret

## Supplementary

- [[quantum-threats]] — how Shor's and Grover's algorithms threaten current signature schemes and hash functions, and what post-quantum migration looks like *(supplementary)*
