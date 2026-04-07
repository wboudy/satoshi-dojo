# Topic Analysis

**Purpose:** Finalize topic list and file plan based on all available signals.

**Sources used:**
- Your bullet points from class (primary — what was actually covered)
- Lecture slides L0-L6, L10, L13, L16 (confirmed framing and terminology)
- Practice midterm from Nov 2024 (shows Green's *testing style*, not necessarily this year's topics)

**Important caveat:** The practice midterm is ONE data point from a prior year. It tells us HOW Green tests (reasoning over recall, tricky T/F, code review, protocol analysis) but NOT what specific topics will appear in 2026. All lecture topics should be treated as testable.

---

## What the Practice Midterm Reveals

The exam has 3 sections with very specific testing patterns:

### Problem 1: T/F/Unknown (25 pts) — 10 questions
Tests whether you *really* understand mechanisms, not just definitions. Questions are deliberately tricky. Topics tested:
- Hash functions + Merkle trees (collision resistance inheritance)
- Bitcoin Script (scriptPubKey doesn't always need sig verification)
- PoW mining (memoryless property — previous work is irrelevant)
- Ethereum mempool mechanics
- Selfish mining (does NOT require 51%)
- Smart contract transparency (no secrets on-chain)
- MEV sandwich attacks on AMMs
- Optimistic rollups + data availability
- Tornado Cash nullifiers
- EXTCODEHASH and constructor bytecode

### Problem 2: Medium Answers (40 pts) — 3 questions
Requires you to *reason about designs*, not just recall facts:
1. **Contract address computation** — compare SHA3(sender||code) vs SHA3(sender||nonce), pros/cons → tests hash functions + Ethereum internals
2. **MEV mitigation** — analyze a commit-reveal scheme → tests commitment schemes + MEV
3. **Tornado Cash protocol** — explain the ZK proof statement for withdrawal, why it provides privacy + soundness → tests ZK proofs + nullifiers + commitment schemes

### Problem 3: Solidity Code Review (35 pts)
Read real Solidity code, find bugs:
- **Reentrancy** — balance updated AFTER external call (classic)
- **EXTCODEHASH bypass** — constructor code not in code hash, so verification can be fooled
- Multi-contract security analysis (ERC20 + Registry + Manager)

### Exam Pattern Summary
- **Heavy emphasis on "why" and "what breaks if"** — not definitions
- **Commitment schemes show up everywhere** — Tornado Cash, MEV mitigation, hash functions
- **Smart contract security is a code-reading exercise** — must understand Solidity patterns
- **The "Unknown" option** means some T/F questions are genuinely ambiguous — need deep understanding

---

## Lecture Coverage Map

| Lecture | Topics | Notes |
|---------|--------|-------|
| L0 | Course intro, crypto background, hash functions, collision resistance, birthday bound | Foundational |
| L1 | Consensus intro, distributed systems, Sybil attacks, impossibility results | Foundational |
| L2 | Hash pointers, blockchain data structure, digital signatures (UF-CMA) | Foundational |
| L3 | Consensus continued, formal definitions, why naive P2P fails | Foundational |
| L4 | Bitcoin mining, difficulty target, fork resolution (heaviest chain), adversary analysis | Core |
| L5 | ScroogeCoin, distributed consensus, PSL/FLP impossibility, PoW as Sybil resistance | Core |
| L6 | Bitcoin block structure, Merkle trees, P2P networking, transition to smart contracts | Core |
| L7-L9 | *Slides missing* — likely Ethereum/EVM, smart contracts, Solidity | Probably core |
| L10 | Anonymity, pseudonymity vs unlinkability, Bitcoin privacy, Chaum blind sigs, Zerocoin/Zerocash | Core — exam tested this |
| L11-L12 | *Slides missing* — likely DeFi, AMMs, MEV, ZK proofs | Probably core |
| L13 | Smart contract security: reentrancy, integer overflow, upgrades/proxies, The Purge | Core — exam tested this |
| L14-L15 | *Slides missing* — likely more ZK, Tornado Cash, rollups | Probably core |
| L16 | Scaling: payment channels, scalability problem, off-chain txns | Core |

**Missing slides (L7-9, L11-12, L14-15):** These gaps likely cover Ethereum/EVM details, DeFi/AMMs, MEV, ZK proofs, and Tornado Cash — all heavily tested on the midterm. Your bullet points fill these gaps well.

---

## Final File Plan

All lecture topics treated as equally testable. The practice midterm tells us Green's *style* (reasoning-heavy, tricky T/F, code review), not which specific topics he'll pick this year. Files are grouped by theme, not priority.

### Cryptographic Foundations

| File | Covers | Prereqs |
|------|--------|---------|
| `crypto-math-foundations.md` | Modular arithmetic, finite fields/groups, generators, DLP, elliptic curve basics (point addition, scalar multiplication) | — |
| `hash-functions.md` | SHA-2, collision resistance, preimage resistance, birthday bound, random oracle model | — |
| `merkle-trees.md` | Structure, tamper evidence, collision resistance inheritance from H | hash-functions |
| `hash-pointers.md` | Pointer + hash, tamper-evident retrieval, blockchain as linked list | hash-functions |
| `commitment-schemes.md` | Hiding, binding, commit-reveal pattern | hash-functions |
| `digital-signatures.md` | ECDSA, Schnorr, UF-CMA, keygen/sign/verify, Lamport (H2 subsection) | crypto-math-foundations |
| `public-key-cryptography.md` | PKC vs passwords, key pairs, DLP/ECDLP why it's secure | crypto-math-foundations |

### Consensus

| File | Covers |
|------|--------|
| `distributed-consensus.md` | Formal definition, PSL/FLP impossibility, synchrony assumptions, ScroogeCoin |
| `sybil-attacks.md` | Why identity-free consensus is hard, PoW as Sybil resistance |
| `proof-of-work.md` | Mining, difficulty target, adjustment, memoryless property, nonce search |
| `proof-of-stake.md` | Ethereum Merge, validators, nothing-at-stake |
| `bft-consensus.md` | 3f+1 rule, PBFT three-phase, Nakamoto vs classical comparison |
| `selfish-mining.md` | Attack strategy, does NOT require 51%, withholding blocks |
| `51-percent-attack.md` | Feasibility, game theory, hash power analysis |
| `fork-resolution.md` | Heaviest chain rule, simultaneous blocks, network partitions |

### Bitcoin

| File | Covers |
|------|--------|
| `bitcoin-block-structure.md` | Block header, prev hash, nonce, bits, merkle root, coinbase tx |
| `bitcoin-script.md` | scriptPubKey, scriptSig, no global state, opcodes, not always sig verification |
| `bitcoin-transactions.md` | UTXO model, transaction finality, block depth reliability |
| `bitcoin-p2p-network.md` | Gossip/flood, TCP, node discovery, transaction propagation |
| `bitcoin-economics.md` | Halving, 21M cap, geometric series, satoshis, block rewards |

### Smart Contracts & Ethereum

| File | Covers | Notes |
|------|--------|-------|
| `smart-contracts-overview.md` | Execution models, "code is law" (Szabo), deterministic, state updates | |
| `ethereum-execution-model.md` | Account model vs UTXO, EVM, gas, mempool, state, no on-chain secrets, tx fees | |
| `contract-address-computation.md` | CREATE (sender+nonce) vs CREATE2 (sender+salt+code), pros/cons | Full exam question in practice midterm |
| `smart-contract-security.md` | **Hub file** — overview of vulnerability classes, links to reentrancy + extcodehash | Links to detail files, doesn't duplicate |
| `reentrancy.md` | Attack pattern, check-effects-interactions, DAO hack, code example | Up to 1000 words (code-heavy) |
| `extcodehash.md` | What it returns, constructor code NOT included, security implications | |
| `proxy-contracts.md` | Upgrading immutable contracts, delegatecall pattern | |

### DeFi

| File | Covers |
|------|--------|
| `amms.md` | Constant product formula, Uniswap, liquidity pools, slippage, arbitrage (H2) |
| `mev.md` | Sandwich attacks, transaction reordering, front/back-running, flash loans (H2) |

### Privacy & Anonymity

| File | Covers |
|------|--------|
| `privacy-fundamentals.md` | Pseudonymity vs anonymity, unlinkability, anonymity sets, privacy chains as examples |
| `chaum-ecash.md` | Blind signatures (RSA blinding construction + envelope analogy), DigiCash, centralized anonymous cash |
| `chain-analysis.md` | Shared spending heuristic, de-anonymization, Chainalysis, KYC |
| `mixers-and-tumblers.md` | CoinJoin, mixnets, Bitcoin Fog, Wasabi |
| `tornado-cash.md` | Deposit/withdraw protocol, note commitments, nullifiers, ZK proof statement |
| `nullifiers.md` | Prevent double-spending in private systems, must be tracked on-chain |
| `monero.md` | Ring signatures, stealth addresses — distinct privacy approach |

### Zero-Knowledge Proofs

| File | Covers | Notes |
|------|--------|-------|
| `zk-proof-fundamentals.md` | Witness, public/private inputs, completeness, soundness, succinctness | |
| `fiat-shamir-heuristic.md` | Interactive → non-interactive transform, connection to Schnorr sigs and ZK proofs | Promoted to standalone — cross-cutting concept |
| `zk-snarks-vs-starks.md` | Proof size, verification speed, trusted setup (Powers of Tau, toxic waste, MPC ceremony), transparency | Trusted setup gets real depth per blockchain expert |

### Scaling

| File | Covers |
|------|--------|
| `blockchain-trilemma.md` | Decentralization vs security vs scalability |
| `scaling-overview.md` | L1 vs L2 framing, payment channels, off-chain txns, why bigger blocks don't work, block size limits |
| `optimistic-rollups.md` | Fraud proofs, challenge window, data availability, Optimism, Arbitrum, OP Stack |
| `zk-rollups.md` | Validity proofs, faster finality, zkSync, Starknet, Polygon zkEVM |

### Supplementary (lightweight standalone files)

| File | Covers |
|------|--------|
| `quantum-threats.md` | Shor's algorithm, Grover's algorithm, increasing key size |
| `oracles.md` | Price feeds, prediction markets, oracle problem, tokenizing real-world assets |

### Skipped (color/anecdotes, not file-worthy)

Worldcoin, volunteer computing, PayPal, corporate BTC holdings, SVB, wrench attacks, Busy Beaver, Ledger hardware wallets, Coinbase/KYC (mentioned in chain-analysis).

---

## Final Counts

- **Standalone topic files:** 45 (implemented)
- **MOC files:** 8 (implemented)
- **Reference files:** 4 (practice-midterm, hw1a, hw1b, hw2)
- **Manifest:** 1 (with routing keywords)
- **Student profile:** 1 (pre-seeded, gitignored)
- **CLAUDE.md:** 1 (128 lines, Tosh persona)
- **Skipped items:** ~10 (folded as mentions or dropped)

---

## Changes from Expert Review

| Change | Source | Rationale |
|--------|--------|-----------|
| Added `crypto-math-foundations.md` | Blockchain expert | Green is a cryptographer — DLP/groups/ECC underpin sigs and ZK |
| Promoted Fiat-Shamir to standalone | Blockchain expert | Cross-cutting: connects Schnorr, ZK, commitments |
| `smart-contract-security.md` → hub file | Blockchain expert | Links to reentrancy + extcodehash, no duplication |
| Added `prereqs` frontmatter field | ML + Obsidian + Blockchain | Teaching order is directional, `related` is not |
| Plain slugs in YAML (not wikilinks) | SWE agent | Cleaner, less confusing for agent generation |
| Flat list profile (not markdown table) | SWE agent | More reliably machine-editable |
| Misconception tracking in profile | ML expert | Wrong beliefs need targeted correction |
| Confidence decay rule | ML expert | Spaced repetition: solid → shaky after 5 sessions |
| Teaching mode for `none` topics | ML expert | No Socratic ambush on unseen material |
| Metacognitive check before probing | ML expert | "How confident do you feel?" prevents frustration |
| 1-hop traversal limit | IR expert | Prevents context avalanche |
| Retrieval keywords in manifest | IR expert | Better routing for oblique questions |
| Manifest embedded in CLAUDE.md | SWE agent | Saves one file read per interaction |
| MOC files per theme | Obsidian expert | Human browsing entry points |
| Optional Example + Common Misconceptions sections | Obsidian expert | Less rigid template, supports Green's T/F style |
| 1000-word cap for code-heavy files | IR expert | Reentrancy etc. need code examples |
| Gitignore student-profile.md | SWE agent | Local state, not content |
| Chaum blind sigs: RSA construction depth | Blockchain expert | Green co-founded Zcash, not just the analogy |
| Trusted setup: real depth | Blockchain expert | Powers of Tau, toxic waste, MPC ceremony |
| Dead link validation script | IR expert | Catch broken wikilinks after generation |
| Out-of-scope question handling | IR expert | Flag when answering outside the vault |

---

## Remaining Decisions

| # | Question | Status |
|---|----------|--------|
| 1 | File plan | **Ready for your approval** |
| 2 | Anything from missing lectures (L7-9, L11-12, L14-15) you remember being emphasized? | Open |
