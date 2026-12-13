<p align="center"><img src="https://raw.githubusercontent.com/Zyronix-protocol/Zyronix/main/assets/brand/zyronix.webp" width="120" alt="Zyronix logo"></p>

<h1 align="center">Zyronix Protocol</h1>
<p align="center"><strong>Private Intelligence. Public Proof.</strong></p>
<p align="center">Open-source, Stellar-native infrastructure for verifiable machine intelligence.</p>

## What we are building

Zyronix connects privacy-preserving machine-learning evaluation with public, programmable trust on Stellar. Developers can commit to a model and benchmark, prove a precisely specified evaluation using zero-knowledge cryptography, and verify the resulting claim through Soroban smart contracts without disclosing private model parameters or benchmark rows.

Certificates can be consumed by downstream contracts to enforce explicit, subject-bound trust policies. Zyronix is not a token, payment application, or general-purpose AI host.

## The protocol

- **Private evaluation:** deterministic ML preparation and Groth16 proof generation for restricted, explicitly defined evaluation relations.
- **Stellar verification:** Soroban verifier contracts, registries, admitted verification keys and revocable certificates.
- **Composable trust:** downstream contracts can check a pinned issuer and policy before authorizing an action.
- **Developer infrastructure:** Rust, TypeScript and Python SDKs, CLI, verification workspace and event history tooling.

Core V2 uses an experimental BLS12-381 implementation with historical synthetic Testnet certification and downstream policy evidence. The original BN254 reference is restricted to demonstrations. Agent capability passports, scoped delegation and separately proven inference are development goals, not completed features.

## Start building

| Resource | Link |
| --- | --- |
| Main monorepo | [Zyronix](https://github.com/Zyronix-protocol/Zyronix) |
| Developer documentation | [Documentation](https://github.com/Zyronix-protocol/Zyronix/tree/main/docs) |
| Protocol design | [Architecture](https://github.com/Zyronix-protocol/Zyronix/blob/main/ARCHITECTURE.md) |
| Testnet evidence | [Core V2 deployment notes](https://github.com/Zyronix-protocol/Zyronix/blob/main/docs/bls-testnet.md) |
| Development priorities | [Roadmap](https://github.com/Zyronix-protocol/Zyronix/blob/main/ROADMAP.md) |
| Contribute | [Contribution guide](https://github.com/Zyronix-protocol/Zyronix/blob/main/CONTRIBUTING.md) · [Open issues](https://github.com/Zyronix-protocol/Zyronix/issues) |
| Security | [Security policy](https://github.com/Zyronix-protocol/Zyronix/blob/main/SECURITY.md) |

We welcome focused contributions in Soroban, zero-knowledge cryptography, SDKs, testing, developer experience and documentation. Review the existing issues and coordinate your approach before opening a pull request.

**Maturity:** experimental reference software; not independently audited or ready for production trust decisions. Testnet evidence is historical and availability may change. Use synthetic data and never publish private witnesses or signing keys.

Licensed under [Apache 2.0](https://github.com/Zyronix-protocol/Zyronix/blob/main/LICENSE).
