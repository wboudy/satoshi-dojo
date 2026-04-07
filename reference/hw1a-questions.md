# HW1a Reference Summary

## Overview

Individual written assignment (EN.601.441/641), submitted Feb 7, 2026. Covers hash function collision probability, small-domain preimage attacks, Lamport-style one-time signatures, PoW vs. collision resistance, and Bitcoin finality.

---

## Topics Covered & Student's Demonstrated Understanding

### Hash Functions (Birthday Bound)

- **Question:** Given a 32-bit hash function, (1) how many pairs can be formed from N messages, (2) concrete count for N = 2^16, and (3) probability of finding at least one collision at that N.
- **What student demonstrated:** Correctly identified the combinatorics as N-choose-2 = N(N-1)/2. Calculated the concrete value accurately (~2.147 billion). Used the Poisson approximation correctly — computed expected collisions as (pairs × 1/2^32) ≈ 0.4999, then applied 1 − e^(−λ) to get ~39.3%. Shows comfort moving between combinatorics, expected value, and probability approximations.
- **Note on part 2:** Student wrote (2^32 − 2^16)/2 rather than N(N−1)/2 evaluated at N=2^16. The numeric result is correct but the formula expression is slightly non-standard — worth a quick check that they can generalize.
- **Potential gaps:** Did not explicitly name this the "birthday bound" or connect it to the general rule of thumb (collisions expected around 2^(n/2) messages). May not yet have the intuition that 2^16 ≈ 2^(32/2) is exactly the birthday threshold, which is the conceptual punch line of the problem.

---

### Hash Functions II (Phone Number Privacy)

- **Question:** A messaging app hashes phone numbers to protect address book contents from the server. Why does this fail for 10-digit phone numbers?
- **What student demonstrated:** Correctly identified that the small, enumerable input space (10^10 possible phone numbers) makes a preimage dictionary attack trivial. Described the exact attack: hash all possible phone numbers offline, store a lookup table, then invert any observed hash. Shows understanding that hash functions do not provide security when the input space is exhaustively searchable.
- **Potential gaps:** Did not use the term "preimage attack" or explicitly frame this as a failure of the assumption that hash functions are hard to invert when inputs are low-entropy. No mention of salting as a mitigation. The answer is correct but could be more precisely connected to the security definition.

---

### Building Signatures (Lamport)

- **Question:** Four sub-questions on a Lamport one-time signature scheme: (1) how to verify, (2) why single-use forgery fails, (3) what happens with key reuse, (4) analyze a modified scheme that omits strings for 0-bits.
- **What student demonstrated:**
  - *Verification (Q1):* Correctly described hashing the signature strings and comparing against the matching row (0 or 1) of the verification key. Solid understanding of the verify procedure.
  - *Forgery after one signature (Q2):* Correctly argued that forging a different message requires knowing secret key strings for positions where the new hash differs from the original — strings Mallory has never seen. Also independently cited preimage resistance as a second barrier. Shows good intuition about why the scheme is secure in the one-use case.
  - *Key reuse (Q3):* Correctly identified that each signature reveals k out of 2k secret strings. Analyzed that after enough messages, both strings at each position are eventually revealed. Stated "in log k messages the entire secret key is revealed in expectation" — this reasoning is directionally right but the "log k" figure is informal/approximate rather than rigorously derived.
  - *Modified scheme — omit 0-bit strings (Q4):* Correctly described the modified verification procedure (index into vk using positions of 1-bits in the hash). Correctly identified two attack vectors: (a) accumulate 1-vector entries across multiple signatures; (b) immediately forge any message whose hash's 1-bit positions are a subset of a previously signed message's 1-bit positions. Strong answer — demonstrates structural thinking about what information the signature leaks.
- **Potential gaps:** Q3 "log k" claim is hand-wavy; a cleaner framing is that with two messages, any position where the two hashes differ reveals the second string, and after O(k) messages in expectation all positions are covered. The student understands the conclusion but the probabilistic reasoning is approximate. Q2 could more explicitly name collision resistance (not just preimage resistance) as the relevant property for the "same hash" edge case.

---

### PoW Difficulty

- **Question:** Construct a collision-resistant hash function H' that is NOT proof-of-work secure, and prove H' is collision resistant via reduction to H.
- **What student demonstrated:** Constructed H'(p, s) = s || H(p, s) (prepending the solution bits to the digest). Correctly argued that setting s = 0...0 (all zeros) makes the output always satisfy any fixed difficulty threshold once |s| is large enough — an O(1) solution, breaking PoW. Gave a clean reduction for collision resistance: a collision on H' implies the last n bits match, which is a collision on H, contradicting H's collision resistance.
- **Potential gaps:** The construction is correct and the reduction is valid. The student might benefit from being pushed on the formal definition of reduction (negligible advantage, polynomial time) since the argument is stated informally. Also worth confirming they understand *why* this matters conceptually — that PoW security is a strictly stronger property than collision resistance, not implied by it.

---

### Bitcoin (Transaction Finality)

- **Question:** Why is a transaction in the most recent block less reliable than one several blocks deep?
- **What student demonstrated:** Correctly explained that the latest block can be orphaned if two miners solve simultaneously and the network hasn't converged — nodes will adopt the longest chain and discard the losing block. Correctly noted that deeper blocks are safe because all honest miners have built on top of them (economic incentive to mine at the chain tip). Mentioned 51% attacks as the exception that can rewrite deeper history.
- **Potential gaps:** The description of orphan resolution slightly conflates the mechanism ("your miner copies their newest 2 blocks") — the actual rule is simply longest-chain wins, not that miners copy exactly 2 blocks. The intuition is right but the description is imprecise. No mention of the 6-confirmation rule of thumb or probabilistic quantification (Nakamoto's analysis). The 51% attack mention is accurate but brief.

---

## Topics This Maps To

- `hash-functions` — collision resistance, birthday bound, preimage resistance
- `hash-functions-small-domain` — low-entropy inputs, dictionary/rainbow-table attacks
- `lamport-signatures` — one-time signatures, key reuse vulnerability, Lamport construction
- `pow-difficulty` — proof-of-work security definition, relation to collision resistance
- `bitcoin-finality` — longest-chain rule, orphan blocks, confirmations, 51% attack
