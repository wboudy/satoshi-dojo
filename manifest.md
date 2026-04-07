# Satoshi Dojo — Topic Manifest

> Auto-generated topic index. Each entry links to a topic file with a description and routing keywords.

---

## Cryptographic Foundations

### Cryptographic Hash Functions
topics/hash-functions.md — One-way fixed-length digests: SHA-256, collision resistance, birthday bound
Keywords: birthday attack, sha256, one-way function, preimage resistance, pigeonhole

### Hash Pointers
topics/hash-pointers.md — Pointers paired with hashes to detect tampering in linked data structures
Keywords: tamper evident, linked list integrity, chain of hashes, data verification, append-only

### Merkle Trees
topics/merkle-trees.md — Binary hash trees for logarithmic-size inclusion proofs over large datasets
Keywords: merkle proof, transaction verification, light client, SPV, log-n proof

### Cryptographic Math Foundations
topics/crypto-math-foundations.md — Modular arithmetic, elliptic curves, and the discrete log problem
Keywords: elliptic curve, discrete logarithm, finite field, secp256k1, group theory

### Public-Key Cryptography
topics/public-key-cryptography.md — Asymmetric key pairs: private keys sign, public keys verify
Keywords: key pair, asymmetric encryption, ECDLP, trapdoor function, address derivation

### Digital Signatures
topics/digital-signatures.md — ECDSA signing and verification for transaction authentication
Keywords: ECDSA, sign and verify, unforgeable, nonce reuse, transaction authorization

### Commitment Schemes
topics/commitment-schemes.md — Lock in a value without revealing it; open later to prove what it was
Keywords: commit reveal, hiding and binding, sealed envelope, hash commitment, blinding factor

### Fiat-Shamir Heuristic
topics/fiat-shamir-heuristic.md — Convert interactive proofs to non-interactive via hash challenges
Keywords: random oracle, non-interactive proof, sigma protocol, transcript binding, challenge hash

### Quantum Threats to Cryptography
topics/quantum-threats.md — Shor's and Grover's algorithms threaten keys and hashes respectively
Keywords: shor algorithm, post-quantum, harvest now decrypt later, quantum computer, lattice cryptography

---

## Consensus

### Distributed Consensus
topics/distributed-consensus.md — Agreement among nodes despite failures; FLP impossibility and PSL bounds
Keywords: FLP impossibility, byzantine generals, agreement protocol, ScroogeCoin, synchrony assumption

### Byzantine Fault Tolerant Consensus
topics/bft-consensus.md — Tolerating malicious nodes via PBFT and 3f+1 threshold
Keywords: PBFT, two-thirds majority, message complexity, byzantine fault, deterministic finality

### Sybil Attacks
topics/sybil-attacks.md — Flooding a network with fake identities to dominate voting
Keywords: fake identities, identity cost, one-node-one-vote, permissionless, node spam

### Selfish Mining
topics/selfish-mining.md — Withholding blocks to waste honest miners' work and earn outsized rewards
Keywords: block withholding, 33 percent threshold, private chain, Eyal Sirer, mining strategy

### 51% Attack
topics/51-percent-attack.md — Majority hash power enables double-spends and chain reorganization
Keywords: double spend, chain reorg, majority hashrate, confirmation depth, race attack

---

## Bitcoin

### Proof of Work
topics/proof-of-work.md — Mining puzzle: find a nonce so the block hash falls below a target
Keywords: how does mining work, difficulty adjustment, nonce, hashcash, memoryless property

### Proof of Stake
topics/proof-of-stake.md — Validators lock capital instead of burning energy; slashing punishes cheats
Keywords: staking, slashing, nothing at stake, the merge, validator selection

### Bitcoin Block Structure
topics/bitcoin-block-structure.md — Header fields, coinbase tx, and how blocks commit to their contents
Keywords: block header, coinbase transaction, nonce field, previous hash, block weight

### Bitcoin Transactions
topics/bitcoin-transactions.md — UTXO model: spending destroys old outputs and creates new ones
Keywords: UTXO, unspent output, transaction fee, double spend prevention, six confirmations

### Bitcoin Script
topics/bitcoin-script.md — Stack-based non-Turing-complete language for spending conditions
Keywords: scriptPubKey, OP_CHECKSIG, P2PKH, locking script, stack language

### Bitcoin P2P Network
topics/bitcoin-p2p-network.md — Unstructured gossip protocol for propagating transactions and blocks
Keywords: gossip protocol, flood relay, eclipse attack, peer discovery, mempool propagation

### Bitcoin Economics
topics/bitcoin-economics.md — Fixed 21M supply, halving schedule, and the fee market transition
Keywords: halving, 21 million cap, block reward, deflationary, fee market

### Fork Resolution
topics/fork-resolution.md — Heaviest-chain rule resolves competing blocks into one canonical chain
Keywords: longest chain, orphan block, chain reorganization, heaviest chain, stale block

---

## Smart Contracts & Ethereum

### Smart Contracts Overview
topics/smart-contracts-overview.md — On-chain programs enforcing rules automatically; code is law
Keywords: code is law, Nick Szabo, deterministic execution, escrow, composability

### Ethereum Execution Model
topics/ethereum-execution-model.md — Account-based state, EVM opcodes, gas metering, public mempool
Keywords: EVM, gas limit, account model, storage slots, can contracts hold secrets

### Contract Address Computation
topics/contract-address-computation.md — CREATE and CREATE2 derive addresses deterministically from inputs
Keywords: CREATE2, deterministic address, keccak256, nonce-based deploy, counterfactual

### EXTCODEHASH
topics/extcodehash.md — Opcode returning bytecode hash; unreliable during constructor execution
Keywords: bytecode verification, constructor bypass, is it an EOA, code hash check, EIP-1052

### Proxy Contracts
topics/proxy-contracts.md — Separating storage from logic via DELEGATECALL for upgradeable contracts
Keywords: DELEGATECALL, upgradeable contract, storage collision, implementation pointer, EIP-1967

### Reentrancy
topics/reentrancy.md — External call before state update lets attacker re-enter and drain funds
Keywords: DAO hack, checks effects interactions, recursive call, withdraw exploit, callback attack

### Smart Contract Security
topics/smart-contract-security.md — Vulnerability classes: overflow, access control, front-running, reentrancy
Keywords: integer overflow, access control, SafeMath, audit checklist, common vulnerabilities

### Oracles and Off-Chain Data
topics/oracles.md — Feeding real-world data into contracts; the trust problem of external inputs
Keywords: Chainlink, oracle problem, price feed, prediction market, real world assets

---

## DeFi

### Automated Market Makers
topics/amms.md — Liquidity pools with constant-product pricing replace traditional order books
Keywords: Uniswap, constant product, impermanent loss, liquidity pool, price slippage

### Miner/Maximal Extractable Value
topics/mev.md — Profit from controlling transaction ordering: front-running and sandwich attacks
Keywords: sandwich attack, front-running, flashbots, flash loan, transaction ordering

---

## Privacy & Anonymity

### Privacy Fundamentals
topics/privacy-fundamentals.md — Pseudonymity vs anonymity; unlinkability and anonymity sets
Keywords: pseudonymous vs anonymous, anonymity set, linkability, public ledger, metadata leaks

### Chain Analysis
topics/chain-analysis.md — De-anonymizing Bitcoin users via transaction graph and KYC linkage
Keywords: Chainalysis, address clustering, shared input heuristic, KYC exchange, deanonymization

### Chaum eCash and Blind Signatures
topics/chaum-ecash.md — Blind RSA signatures let a bank sign coins it cannot later trace
Keywords: blind signature, David Chaum, untraceable payment, RSA blinding, digital cash

### Mixers and Tumblers
topics/mixers-and-tumblers.md — Breaking the transaction graph via CoinJoin, mixnets, or custodial mixing
Keywords: CoinJoin, Wasabi wallet, mixing service, equal denomination, timing analysis

### Monero
topics/monero.md — Mandatory privacy via ring signatures, stealth addresses, and RingCT
Keywords: ring signature, stealth address, key image, Pedersen commitment, privacy coin

### Tornado Cash
topics/tornado-cash.md — ZK-SNARK mixer on Ethereum breaking deposit-withdrawal links cryptographically
Keywords: deposit withdrawal unlinkability, ZK mixer, Merkle commitment, OFAC sanctions, note commitment

### Nullifiers
topics/nullifiers.md — Deterministic spending tags preventing double-spends in private systems
Keywords: double spend prevention private, spending tag, nullifier set, Zcash nullifier, append-only registry

---

## Zero-Knowledge Proofs

### Zero-Knowledge Proof Fundamentals
topics/zk-proof-fundamentals.md — Prove a statement is true without revealing why: completeness, soundness, ZK
Keywords: completeness soundness, witness, ZK circuit, prove without revealing, succinct proof

### ZK-SNARKs vs ZK-STARKs
topics/zk-snarks-vs-starks.md — Tiny proofs with trusted setup (SNARKs) vs transparent larger proofs (STARKs)
Keywords: trusted setup, transparent proof, elliptic curve pairing, proof size tradeoff, Groth16

---

## Scaling

### Blockchain Trilemma
topics/blockchain-trilemma.md — Decentralization, security, scalability: optimize two, sacrifice the third
Keywords: Vitalik trilemma, throughput tradeoff, 7 tps, L1 limitations, decentralization vs speed

### Scaling Overview
topics/scaling-overview.md — L1 vs L2 strategies: payment channels, rollups, and the block size debate
Keywords: Lightning Network, payment channel, L2, block size wars, off-chain execution

### Optimistic Rollups
topics/optimistic-rollups.md — Off-chain execution with fraud proofs and a 7-day challenge window
Keywords: fraud proof, challenge window, Arbitrum, Optimism, 7 day withdrawal

### ZK Rollups
topics/zk-rollups.md — Off-chain execution proven correct via validity proofs posted to L1
Keywords: validity proof, zkSync, Starknet, instant finality, Polygon zkEVM

