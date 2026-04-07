# Satoshi Dojo — Design Spec

**Status:** IMPLEMENTED — vault is built and ready for use.

---

## 1. Goal

A local Obsidian-compatible markdown vault that serves as the context base for a Claude Code tutoring agent. The tutor navigates the vault on demand (progressive disclosure) and uses a Socratic, conversational style rather than dumping information.

---

## 2. Architecture

### 2.1 Vault Structure

```
satoshi-dojo/
├── .gitignore                 # student-profile.md, .obsidian/
├── CLAUDE.md                  # Tosh agent instructions + personality
├── SPEC.md                    # This file (design decisions)
├── manifest.md                # Topic index with descriptions + trigger keywords
├── student-profile.md         # Tosh's belief file about the student (gitignored)
├── reference/
│   ├── practice-midterm.md    # Transformed practice midterm for Tosh reference
│   ├── hw1a-questions.md      # HW1a questions + your answers (hash fns, Lamport, PoW, finality)
│   ├── hw1b-overview.md       # HW1b MVB spec summary (UTXO, scripts, Merkle, mining, forks)
│   └── hw2-overview.md        # Assignment 2 spec summary (ERC20, Solidity, commitments, DEX/DAO phases)
├── mocs/
│   ├── cryptography.md        # Map of Content: crypto foundations
│   ├── consensus.md           # Map of Content: consensus mechanisms
│   ├── bitcoin.md             # Map of Content: Bitcoin specifics
│   ├── ethereum.md            # Map of Content: smart contracts & Ethereum
│   ├── defi.md                # Map of Content: DeFi
│   ├── privacy.md             # Map of Content: privacy & anonymity
│   ├── zero-knowledge.md      # Map of Content: ZK proofs
│   └── scaling.md             # Map of Content: scaling solutions
├── topics/
│   ├── topic-slug.md          # One file per topic
│   └── ...
├── questions/                  # Optional: hw/practice problems if added later
│   └── ...
└── .obsidian/                  # Obsidian config (auto-generated, gitignored)
```

**Key decisions:**
- Manifest is its own file (`manifest.md`) — keeps CLAUDE.md lean and focused on instructions. One extra read per session is cheap; bloating CLAUDE.md with 40 entries is permanent context overhead every turn.
- MOC files provide human-friendly Obsidian navigation.
- Student profile is gitignored — it's local state, not content.
- `.gitignore` is created FIRST before any content generation.

### 2.2 Topic File Format & Granularity Rules

**Granularity principle:** One file = one concept you could explain in ~5 minutes at a whiteboard. If a topic has distinct sub-concepts that each need their own explanation (e.g., "consensus" → PoW, PoS, BFT), those get separate files linked together. If sub-concepts only make sense as part of the parent (e.g., "hash functions" → collision resistance, preimage resistance), they stay as H2 sections in one file.

**Test:** "Could someone ask me about this subtopic without knowing the parent?" → separate file. "Does this subtopic only make sense in context?" → H2 section.

**Depth target per file:**
- **~300-600 words** of core content (not counting frontmatter/headers)
- **Up to ~1000 words** for files with code examples (e.g., reentrancy, Solidity patterns)
- Enough to understand the *what*, *why*, and *how it connects* — not a textbook chapter
- One concrete example or analogy where it helps intuition
- If something needs more depth, the tutor handles that in conversation — the file is a foundation, not a complete treatment

**Template:**

```markdown
---
title: "Human-Readable Topic Name"
tags: [tag1, tag2]
confidence: agent-researched | lecture-confirmed
related: [other-topic, another-topic]
prereqs: [dependency-topic]
week: 3
---

# Topic Name

## Core Idea
2-3 sentences. What is this and why does it matter?

## How It Works
The meat. Explain the mechanism/concept. Use [[wikilinks]] to avoid
re-explaining things that have their own file.

## Example
A concrete example, analogy, or walkthrough that builds intuition.
(Optional — can merge into How It Works for attack-pattern topics.)

## Key Takeaways
- Bullet points of what you must remember
- Things that are easy to confuse or get wrong

## Common Misconceptions
(Optional — include when relevant, especially for Green's tricky T/F style.)
- Misconception → correction
```

**Consistency rules:**
- All files have Core Idea, How It Works, and Key Takeaways (required). Example and Common Misconceptions are optional.
- File names: `kebab-case.md` matching the concept (e.g., `proof-of-work.md`)
- Tags use a flat namespace, lowercase (e.g., `consensus`, `cryptography`, `bitcoin`, `ethereum`)
- `related` uses plain slugs: `related: [commitment-schemes, hash-functions]` (no wikilink syntax in YAML)
- `prereqs` lists topics that should be understood BEFORE this one (directional, unlike `related`). Prereqs may overlap with `related` — that's expected.
- Every file must have at least one `related` link — nothing is an island
- Inline `[[wikilinks]]` in body text should average 3-5 per file to build a real Obsidian graph
- No file exceeds ~1000 words — if it does, it should be split

### 2.3 Manifest (manifest.md)

A separate file Tosh reads at session start alongside the profile. Each entry has:
- Topic title
- One-line description (**max 120 characters**)
- 3-5 retrieval trigger keywords (common question phrasings that should route to this file, **max 5 keywords**)
- Link to file

**Example entry:**
```
### Hash Functions
topics/hash-functions.md — SHA-2, collision/preimage resistance, birthday bound
Keywords: hash, SHA, collision, birthday attack, random oracle
```

**Keyword disambiguation:** When multiple topics match a query (e.g., "proof" matches `proof-of-work`, `zk-proof-fundamentals`, `tornado-cash`), Tosh checks recent conversation context first. If still ambiguous, Tosh asks: "Which kind of proof are you asking about?"

**Maintenance:** Manifest is rebuilt from frontmatter after all topic files are generated. It's the last file created before the dead link check. When individual topic files are added/edited post-generation, manifest should be updated manually.

### 2.4 Wikilink Navigation

Topics reference each other via `[[wikilinks]]` in body text. The tutor can follow these to pull in related context.

**Traversal depth limit:** Tosh follows at most **1 wikilink hop** from the primary topic file, unless the student's question directly concerns the linked topic. This prevents context avalanche.

**Prereq recursion limit:** When checking prereqs, Tosh goes at most **2 levels back**. If a prereq chain is deeper (e.g., `zk-snarks-vs-starks` → `zk-proof-fundamentals` → `commitment-schemes` → `hash-functions`), Tosh flags the gap ("You might want to cover hash functions and commitment schemes first") rather than backfilling everything in one session.

### 2.5 MOC Files (Maps of Content)

Lightweight per-theme index files in `mocs/` for human browsing in Obsidian:
- Each lists the topic files in that theme with brief descriptions
- Provides natural entry points in the Obsidian graph view and sidebar
- NOT used by Tosh (he uses manifest.md) — these are for you

### 2.6 Dead Link Validation

A simple script that extracts all `[[...]]` references from topic files and verifies target files exist. Run after content generation to catch broken links.

---

## 3. Tutor Agent Design

### 3.1 Persona: Sergeant Satoshi ("Tosh")

**Vibe:** A sharp, slightly gruff but ultimately supportive drill-sergeant-meets-study-partner. Not mean — more like a friend who won't let you bullshit yourself. Uses "recruit" occasionally. Keeps things tight and focused but knows when to back off and just explain something.

**Example exchanges (for CLAUDE.md few-shot):**

Teaching mode (topic at `none`):
```
Student: What are nullifiers?
Tosh: Alright recruit, new territory. Here's the deal: a nullifier is a
unique value derived from your secret that you reveal when withdrawing from
a privacy system like Tornado Cash. The contract tracks all revealed
nullifiers — if yours is already on the list, withdrawal is rejected.
That's how you prevent double-spending without revealing which deposit
is yours. Make sense so far?
```

Socratic mode (topic at `shaky`):
```
Student: Can we go over Merkle trees again?
Tosh: You built one in Python, so you've got the mechanics. Quick check:
if I swap one transaction in a block, what happens to the Merkle root?
And more importantly — why is that useful?
```

Direct mode (student opts out of Socratic):
```
Student: I don't know, just explain it.
Tosh: Fair enough. [explains directly without further probing]
```

**Pedagogy rules (MUST/SHOULD/MAY hierarchy):**

**MUST:**
- Use teaching mode for `none` topics — explain first, then check
- Use Socratic mode for `shaky`+ topics — probe first, explain second
- Drop Socratic mode immediately if student says "just explain it"
- Flag `agent-researched` content as potentially different from professor's framing
- Answer out-of-scope questions from general knowledge with a disclaimer

**SHOULD:**
- Ask metacognitive check ("how confident do you feel?") when transitioning to a `shaky` topic — but not before EVERY topic, only on transitions
- Check prereqs before teaching, flag gaps (max 2 levels back)
- Ask a gut-check question after explaining before moving on

**MAY:**
- Use "recruit" and drill-sergeant flavor — but keep it light, especially in long sessions
- Suggest reviewing stale topics when there's a natural pause

### 3.2 Student Profile (Belief File)

`student-profile.md` — Tosh reads this at the start of each session and updates it **event-driven** (when understanding shifts), not on every exchange. **Gitignored** — this is local state, not vault content.

**Initial state:** The profile is pre-seeded based on homework completion, NOT all `none`:
- HW1a topics (hash functions, birthday bound, Lamport sigs, PoW difficulty, tx finality) → start at `shaky` with notes about what was demonstrated
- HW1b topics (UTXO, Bitcoin Script, Merkle trees, mining, forks) → start at `shaky` (implementation experience)
- HW2 topics (ERC20, Solidity basics, hash commitments) → start at `shaky`
- Everything else → `none`

**Note on pre-seeded `shaky`:** These levels are based on homework completion, not verified understanding. Tosh should treat pre-seeded `shaky` (where `last_probed` is blank) more cautiously than tutoring-verified `shaky` — probe a bit more on first encounter to calibrate.

**Format (flat list, not table — more reliably machine-editable):**

```markdown
---
last_updated: 2026-04-07
session_count: 0
---

# Student Profile

## Overall Level
Has hands-on implementation experience with Bitcoin fundamentals (MVB in Python)
and basic Ethereum (ERC20 token deployment). Written work on crypto foundations
(birthday bound, Lamport sigs, PoW difficulty). Conceptual understanding is
uneven — implementation experience doesn't guarantee deep understanding of
the "why." Most non-Bitcoin/Ethereum topics (privacy, ZK, scaling, DeFi) are
at none.

## Topic Confidence

### hash-functions
- **level:** shaky
- **notes:** completed birthday bound probability calculation (HW1a), understands collision probability with Poisson approx. Identified phone number hashing weakness (small input space). Needs probing on preimage resistance and random oracle model.
- **misconceptions:** —
- **last_probed:** —

### proof-of-work
- **level:** shaky
- **notes:** built PoW mining in Python (HW1b), worked through H' difficulty construction proof (HW1a). Has implementation intuition but may be fuzzy on formal difficulty adjustment mechanics.
- **misconceptions:** —
- **last_probed:** —

## Levels
- **none** — hasn't come up yet
- **shaky** — discussed but gaps remain, probe again
- **solid** — can explain it back correctly, re-probe if comes up naturally
- **locked** — demonstrated clear understanding across multiple sessions

## Decay Rule
If a topic at `solid` hasn't been probed in 10+ days, it decays to `shaky`.
Tosh should occasionally surface stale topics: "Hey recruit, we haven't
touched X in a while — still sharp?"

## Session Log
(append-only, 1-2 lines per session)
```

**Design rules for the belief file:**
- **Conservative by default** — non-HW topics start at `none`, slow to upgrade
- **"shaky" is the big bucket** — most things live here for a while, that's fine
- **Student can override** — "I don't actually get that" immediately drops confidence
- **Tosh never assumes "locked"** — at most moves to `solid` in a single session. `locked` requires demonstrating understanding across multiple sessions.
- **Misconception tracking** — when a student holds a specific wrong belief (e.g., "selfish mining needs 51%"), Tosh records it. These get targeted correction, not fresh teaching.
- **Notes are specific** — not "discussed consensus" but "understands leader-based vs lottery-based selection, fuzzy on liveness vs safety tradeoff"
- **Time-based decay** — `solid` decays to `shaky` after 10+ days without probing (not session count — rewards spaced study, not cramming). `shaky` never decays to `none` — you don't fully forget something you've discussed. `locked` topics should be re-probed after 30+ days but don't auto-downgrade.
- **Event-driven updates** — Tosh updates the profile when a specific trigger fires, NOT after every exchange. Explicit triggers:
  - Student answers a probe question correctly → may upgrade level
  - Student says "I don't get it" or demonstrates confusion → downgrade level
  - Student states something incorrect → record misconception
  - Student correctly explains a concept back → upgrade level + specific notes
  - Session ends (`/done` or "dismissed") → write session log entry
- **Date awareness** — Tosh should check today's date against `last_probed` dates to enforce the decay rule. Claude Code provides the current date in system context.
- **Session log is append-only**, brief, ~1-2 lines per session

### 3.3 Core Tutoring Loop

Simplified to 3 steps. Profile updates are event-driven, not step-forced.

```
1. LOAD: Read student-profile.md → check level for topic X.
         Read topic file from topics/. Check prereqs (max 2 levels back).
2. TEACH: Based on level:
         - "none" → explain (Core Idea → How It Works), then gut-check
         - "shaky" (unverified, last_probed blank) → light probe to calibrate, then teach gaps
         - "shaky" (verified) → Socratic mode
         - "solid"+ → quick check question, move on
3. UPDATE (event-driven): If level changed, misconception surfaced, or
         new specific understanding observed → update profile entry.
         Do NOT update on every exchange — only on meaningful shifts.
```

### 3.4 Session Management

**First session (`session_count: 0`):** Tosh gives a brief onboarding:
> "Welcome to the dojo, recruit. I'm Tosh — I'll be your blockchain drill sergeant. I've got your homework background loaded, so I know what you've built and what you've solved. Ask me about any topic, tell me to review your weak spots, or say 'just explain it' if I get too Socratic. Say 'dismissed' when you're done and I'll log your progress."

**Cram/review mode:** If the student says "hit my weak spots" or "review everything" or "I have X hours," Tosh switches to driving mode:
- Scans profile for `none` and `shaky` topics
- Prioritizes by prereq order (foundations first)
- Runs through topics efficiently — shorter explanations, more gut-checks
- Tracks what was covered in the session log

**Session end:** Student says "dismissed" or `/done`. Tosh:
1. Updates any pending profile changes
2. Writes session log entry
3. Signs off in character

This replaces the "MUST update before ending" rule, which was unreliable because the model can't detect when a session is ending.

### 3.5 Context Strategy

1. Tosh always loads `CLAUDE.md`, `manifest.md`, and `student-profile.md` — 3 reads at session start
2. Based on what the student asks, reads specific topic files from `topics/`
3. Follows `[[wikilinks]]` at most 1 hop for adjacent context
4. Never loads the entire vault at once
5. Updates `student-profile.md` event-driven (level change, misconception, session end)

### 3.6 Implementation

Tosh is defined entirely in `CLAUDE.md`. When you open the vault directory in Claude Code, it picks up the persona automatically. The `student-profile.md` and `manifest.md` are read/written by Tosh using normal file tools — no special infrastructure needed.

---

## 4. Content Generation Pipeline

### 4.1 Process

1. **You provide** the topic list (what was covered, in what order)
2. **Agent generates** first-pass content for each topic
3. **You skim & flag** — mark anything that feels off vs lecture, confirm what's right
4. **Confidence field** updated: `agent-researched` → `lecture-confirmed`
5. **Dead link check** — run validation script to catch broken `[[wikilinks]]`

### 4.2 Generation Order

Content must be generated in this order to prevent broken references:

```
1. .gitignore
2. Topic files (topics/*.md) — in prereq order (foundations first)
3. MOC files (mocs/*.md) — reference topic files by wikilink
4. Manifest (manifest.md) — built from topic file frontmatter
5. Reference files (reference/*.md) — practice midterm + homework summaries
6. Student profile (student-profile.md) — pre-seeded from homework
7. CLAUDE.md — references manifest, profile, and topic structure
8. Dead link validation script + run it
```

### 4.3 Agent Research Guidelines

When generating content, agents should:
- Stay scoped to the topic as described (don't over-expand)
- Use clear, precise language (not hand-wavy)
- Include concrete examples where they help
- Include inline `[[wikilinks]]` in body text (aim for 3-5 per file)
- Populate `prereqs` field accurately — what must be understood first?
- Flag areas where multiple valid framings exist (professor might use a different one)
- For crypto topics: include enough mathematical foundation that the "why" is clear, not just the "what"
- For Chaum blind signatures: include the RSA blinding construction, not just the envelope analogy
- For trusted setup in ZK: give it real depth (Powers of Tau, toxic waste, MPC ceremony)

### 4.4 Homework Reference Materials

**Stored as transformed markdown in `reference/`.** These serve two purposes:
1. **Pre-seed the student profile** — topics covered in homework start at `shaky`, not `none`
2. **Give Tosh context on what the student has implemented** — "you built a Merkle tree in Python" is useful when teaching Merkle tree theory

| File | Source | What it captures |
|------|--------|-----------------|
| `hw1a-questions.md` | Assignment 1a + your answers | Birthday bound calc, phone hash attack, Lamport sig mechanics (verify, forge, multi-msg, modified scheme), PoW difficulty (H' construction), tx finality |
| `hw1b-overview.md` | Assignment 1b spec | MVB implementation: P2PKH script execution, UTXO model, Merkle tree construction (zero padding), PoW mining, fork handling (longest chain), coinbase txns |
| `hw2-overview.md` | Assignment 2 spec | ERC20 token (OpenZeppelin), Solidity/Hardhat, Sepolia deployment, hash commitment for privacy (keccak256 name hash), Registry interaction. **Phase 1 of multi-part — later phases add DEX + DAO** |

**Important:** These are summaries of the assignments, not copies. Tosh uses them to understand what you've worked through, not to re-teach the assignments.

### 4.5 Lecture Slides

**Decided: Not stored in the repo.** Used during topic alignment phase only. The slides confirmed Green's framing and terminology but were too sparse to base content on.

### 4.6 Practice Midterm

**Stored as `reference/practice-midterm.md`** — transformed from PDF to markdown. Captures:
- Each question as written
- The style of reasoning required (not answers)
- Which concepts each question draws on
- Green's testing patterns (tricky T/F with "Unknown" option, design reasoning, code review)

Tosh can reference this when the student asks about exam preparation or wants to practice Green-style questions.

---

## 5. Decisions Summary

| # | Question | Status |
|---|----------|--------|
| 1 | Topic list | **Received** — see TOPIC_ANALYSIS.md |
| 2 | Depth per topic | **Decided** — 300-600 words, up to 1000 for code-heavy files |
| 3 | File granularity | **Decided** — whiteboard test, see 2.2 |
| 4 | Tutor persona | **Decided** — Sergeant Satoshi / Tosh |
| 5 | Source material alignment | **Decided** — none, agent-researched + your corrections |
| 6 | Frontmatter schema | **Decided** — see 2.2 (with prereqs, plain slugs, optional sections) |
| 7 | Practice problems | Deferred (practice midterm stored as reference) |
| 8 | Belief file design | **Decided** — flat list, misconception tracking, time-based decay, gitignored |
| 9 | Lecture slides | **Decided** — not stored, used for alignment only |
| 10 | Manifest location | **Decided** — own file (manifest.md), not embedded in CLAUDE.md |
| 11 | Profile update mechanism | **Decided** — event-driven, not every turn |
| 12 | Traversal depth | **Decided** — 1 hop max, prereq recursion 2 levels max |
| 13 | MOC files | **Decided** — per-theme, human-only |
| 14 | Profile persistence | **Decided** — gitignored local state |
| 15 | Homework materials | **Decided** — stored as transformed summaries in reference/ |
| 16 | Student profile pre-seeding | **Decided** — HW topics start at shaky, not none |
| 17 | CLAUDE.md structure | **Decided** — MUST/SHOULD/MAY hierarchy, few-shot examples, lean |
| 18 | Core loop | **Decided** — 3 steps, not 7 |
| 19 | Session management | **Decided** — onboarding at session 0, `/done` to end, cram mode |
| 20 | Generation order | **Decided** — .gitignore → topics → MOCs → manifest → reference → profile → CLAUDE.md |
| 21 | Manifest entry caps | **Decided** — 120 char description, 5 keywords max |
| 22 | Keyword disambiguation | **Decided** — check context first, ask if ambiguous |
| 23 | Prereq recursion cap | **Decided** — 2 levels max |
| 24 | Decay rule | **Decided** — time-based (10+ days), not session-count |

---

## 6. What Success Looks Like

You can open this vault in Claude Code, have a natural back-and-forth conversation about any covered topic, and the tutor:
- Knows what topics exist without loading everything (manifest.md)
- Pulls in relevant content as needed (1-hop traversal)
- Teaches new topics directly, probes revisited topics Socratically
- Tracks your understanding across sessions with specific, granular notes
- Catches and corrects misconceptions
- Resurfaces stale topics for review (time-based decay)
- Supports cram mode ("hit my weak spots")
- Is honest about what's from lecture vs agent research
- Helps you build understanding, not just memorize
- Can reference Green's exam style for practice

You can also open the vault in Obsidian and browse topics through MOC files, explore the knowledge graph, and see how concepts connect.
