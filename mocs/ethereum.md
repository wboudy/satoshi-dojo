# Ethereum

Ethereum's programmable blockchain — from the account model and EVM execution environment, to how contract addresses are derived, and the security vulnerabilities and upgrade patterns that define smart contract engineering.

## Topics

- [[smart-contracts-overview]] — what smart contracts are, the "code is law" principle, and how Ethereum extends Bitcoin's scripting into a Turing-complete execution environment
- [[ethereum-execution-model]] — the account-based model, the EVM, gas metering, the call stack, and how transactions trigger state transitions
- [[contract-address-computation]] — how CREATE and CREATE2 deterministically derive a contract's address from the deployer, nonce, salt, and bytecode
- [[smart-contract-security]] — the attack surface of immutable, value-holding programs: overview of major vulnerability classes and defensive patterns
- [[reentrancy]] — the attack where an external call allows an untrusted contract to re-enter the caller before state is updated, famously exploited in The DAO
- [[extcodehash]] — the EVM opcode that returns the keccak256 of a contract's runtime bytecode, used for on-chain contract verification and guard bypasses
- [[proxy-contracts]] — the pattern of separating storage from logic to enable contract upgrades, including the transparent proxy and UUPS variants
