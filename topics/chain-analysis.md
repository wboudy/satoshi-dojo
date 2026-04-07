---
title: "Chain Analysis"
tags: [privacy, bitcoin]
confidence: agent-researched
related: [privacy-fundamentals, bitcoin-transactions, mixers-and-tumblers]
prereqs: [bitcoin-transactions]
week: 6
---

# Chain Analysis

## Core Idea
Bitcoin's pseudonymity is fragile. Chain analysis is the practice of de-anonymizing Bitcoin users by exploiting patterns in the public transaction graph. Even without knowing anyone's real name, analysts can cluster addresses into likely-common-owner wallets and then attach real identities through external data points.

## How It Works
**Shared spending heuristic**: When a transaction has multiple inputs, those inputs must all be signed by their respective private keys. An entity controlling multiple addresses must produce all those signatures. This strongly implies all input addresses belong to the same entity. Addresses are therefore linked transitively — if A and B appear as inputs together, and later B and C appear together, all three are clustered to the same wallet.

**KYC exchange linkage**: Coinbase, Kraken, and similar exchanges are required by law to collect identity documents (Know Your Customer). When you withdraw Bitcoin from Coinbase to a personal wallet, the exchange's compliance database now links your government ID to that address. Every address in your cluster is now attributable.

**Phone number hashing**: Some applications store hashed phone numbers as identifiers. Phone numbers are not random — there are only approximately 10^10 possible US numbers. An attacker can hash every possible number and build a complete lookup table in seconds. "Anonymized" phone-derived identifiers are therefore trivially reversible. The same preimage-attack logic applies to other low-entropy inputs. See [[bitcoin-transactions]] for why input entropy matters more broadly.

**Transaction graph analysis**: Even without direct identity links, patterns like transaction timing, amounts, and address reuse narrow the anonymity set dramatically. Chainalysis, Elliptic, and CipherTrace are commercial firms that build these graphs and sell them to exchanges, law enforcement, and governments.

**Re-identification through "anonymized" data**: Research has repeatedly shown that transaction graphs, even with addresses replaced by random identifiers, can be re-identified by cross-referencing publicly available information — forum posts, merchant payment addresses, donation pages.

The techniques above are why [[privacy-fundamentals]] describes Bitcoin's privacy as worse than traditional banking. This motivates the use of [[mixers-and-tumblers]] and systems like [[tornado-cash]] to break the transaction graph. Banks hold your data in a private silo; Bitcoin's ledger is globally public and permanent.

## Example
Alice buys 1 BTC on Coinbase in 2019. She sends it to her "private" wallet, then later splits it across three addresses. In 2023, she uses one of those addresses to donate to a public campaign that lists donor addresses. A chain analyst clusters all four addresses via the shared-input heuristic, links the cluster to her Coinbase KYC, and finds her 2019 purchase, all intermediate hops, and the donation — a complete financial history.

## Key Takeaways
- Shared spending heuristic links multiple input addresses to a single entity
- KYC exchanges are the primary real-world identity anchor
- Low-entropy identifiers (phone numbers) are trivially reversible even when hashed
- Transaction graphs are permanent — privacy failures in the future can expose past transactions
- Commercial chain analysis firms make this capability widely accessible to governments and exchanges

## Common Misconceptions
Chain analysis does not require breaking any cryptography. It exploits the public structure of the UTXO graph and behavioral patterns, not cryptographic weaknesses. Using a new address per transaction helps at the margins but does not defeat clustering heuristics.
