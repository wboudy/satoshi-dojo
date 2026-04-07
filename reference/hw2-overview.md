# Assignment 2 Reference Summary — Create Your Token
## Overview
Multi-phase assignment (Phase 1 completed). Solidity + Hardhat + Sepolia testnet.
Course: Blockchains and Cryptocurrencies (601.641/441), Spring 2026.

## What Was Implemented

### ERC20 Token (Phase 1)
- Inherited OpenZeppelin ERC20
- Custom name `"BoToken"` and symbol `"BO"`
- `INITIAL_SUPPLY = 1_000_000 * 10**18` minted to deployer via `_mint(msg.sender, INITIAL_SUPPLY)`
- `transfer()`, `approve()`, `transferFrom()` — all inherited from OpenZeppelin (no custom overrides)
- Deployed to Sepolia testnet at `0xd758E32D7BbB02c924B599402051E1f25760EdC8`

### Registry Interaction
- Registered token with course Registry contract at `0x335f43d6CCFfF66F115D99819158A21c6c6efb10`
- Used hash commitment for privacy: `ethers.solidityPackedKeccak256(["string", "uint256"], ["William Boudy", 42n])`
- Solidity equivalent: `keccak256(abi.encodePacked(name, secret))` — name not stored on-chain, only the hash
- Called `registry.registerStudent(tokenAddress, nameHash)` — transaction confirmed on Sepolia
- Same commit-reveal pattern as Tornado Cash deposits

### Tooling Experience
- Hardhat (development framework — `getContractFactory`, `getContractAt`, `--network sepolia`)
- Ethers.js v6 (`solidityPackedKeccak256`, `getContractFactory`, `getAddress`, `tx.wait()`)
- Sepolia Etherscan (block explorer)
- MetaMask (browser wallet)
- Infura or Alchemy for RPC endpoint

## Upcoming Phases
- Phase 2+: DEX (decentralized exchange) and DAO interaction
- Confirms DeFi/AMM topics are core course material

## Key Conceptual Connections
- Hash commitment pattern connects to: Tornado Cash, MEV mitigation, commitment schemes
- ERC20 standard connects to: smart contract security (practice midterm Problem 3)
- On-chain privacy limitations connects to: privacy fundamentals
- `keccak256` usage connects to: hash functions

## Topics This Maps To
- `commitment-schemes`
- `smart-contracts-overview`
- `ethereum-execution-model`
- `hash-functions`
- `privacy-fundamentals`
- `smart-contract-security`
- `amms`
- `mev`
