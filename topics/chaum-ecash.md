---
title: "Chaum eCash and Blind Signatures"
tags: [privacy, cryptography]
confidence: agent-researched
related: [privacy-fundamentals, digital-signatures, tornado-cash, commitment-schemes]
prereqs: [digital-signatures]
week: 6
---

# Chaum eCash and Blind Signatures

## Core Idea
David Chaum's 1982 paper introduced the first cryptographically anonymous digital cash system. The core insight: a bank should be able to sign a coin without learning which coin it signed, so the bank cannot link a withdrawal to a later deposit. This is achieved through RSA blind signatures.

## How It Works
The scheme uses the multiplicative homomorphism of RSA. Let (e, n) be the bank's public key and d the private key.

**Blinding (by Alice):**
1. Alice chooses a random blinding factor r, where gcd(r, n) = 1.
2. She computes the blinded message: m' = m · r^e mod n
3. She sends m' to the bank for signing.

**Signing (by the bank):**
The bank signs the blinded message: (m')^d = (m · r^e)^d = m^d · r mod n

**Unblinding (by Alice):**
Alice divides out the blinding factor: (m^d · r) / r = m^d mod n

Alice now holds m^d, a valid RSA signature on m — but the bank only ever saw m' = m · r^e, and since r was random, the bank cannot link this signature to the signing request. This is the **unforgeability** guarantee: the bank cannot correlate the signed coin with the withdrawal transaction.

The "carbon envelope" intuition: Alice puts her message in an envelope lined with carbon paper, the bank signs the outside, and Alice removes the envelope to find the signature transferred through — but the bank never saw the message. The math formalizes this: r^e "wraps" the message before the bank sees it, and dividing by r "unwraps" it after.

See [[digital-signatures]] for RSA fundamentals. The blinding trick is closely related to [[commitment-schemes]] — both involve hiding a value until the right moment.

**The limitation**: eCash required a centralized bank to issue and verify coins. The bank was a single point of failure and a trust requirement — if the bank goes offline or becomes adversarial, the system collapses. This fundamental limitation motivated the search for decentralized alternatives, eventually leading to Bitcoin and systems like [[tornado-cash]] that use ZK proofs instead of blind signatures to achieve unlinkability.

DigiCash, Chaum's company, deployed eCash commercially in the 1990s and went bankrupt in 1998 — a cautionary tale about both the business model and the single-point-of-failure risk.

## Example
Alice wants to withdraw $10 anonymously. She generates a random serial number m for her coin, blinds it with r, and sends m·r^e to the bank. The bank debits $10 and returns (m·r^e)^d. Alice unblinds to get m^d. Later, she pays a merchant by sending (m, m^d). The merchant verifies the bank's signature on m and deposits it. The bank has no record linking Alice's withdrawal to this deposit.

## Key Takeaways
- Blind signatures let a bank sign a coin without knowing which coin it signed
- RSA blinding: multiply by r^e before signing, divide by r after — works because RSA is multiplicatively homomorphic
- Bank cannot link withdrawal to deposit: achieves payer anonymity
- Double-spending is prevented by the bank tracking serial numbers
- Centralization is the fatal flaw — motivated decentralized privacy research

## Common Misconceptions
The bank is not just "not looking" — it is mathematically impossible for the bank to link the signed coin to the blinding request, even if it tries. The security is cryptographic, not policy-based.
