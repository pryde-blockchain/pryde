## Pryde

Pryde is a next-generation Layer 1 blockchain built around four fundamental principles that should define modern blockchain infrastructure—but are rarely found together in a single network.

**Post-Quantum Security**

Pryde is secured with post-quantum cryptography from genesis. The protocol is designed to remain secure in the age of quantum computing, eliminating the need for disruptive cryptographic migrations or emergency hard forks in the future.

**Encrypted Transaction Ordering**

Transactions remain encrypted until their execution order has already been finalized. This protocol-level approach prevents front-running, sandwich attacks, and other forms of MEV by design—not through external policies or economic incentives.

**Sub-Second Finality**

The network provides deterministic finality in approximately **500 milliseconds**, allowing transactions to become irreversible almost instantly and enabling real-time decentralized applications.

**Accessible Validation**

Running a validator does not require specialized hardware or expensive infrastructure. Pryde is designed to operate efficiently on commodity hardware, enabling a decentralized validator set with equal voting power across the active committee and reducing the risk of infrastructure-driven centralization.

## Key Features

- 🔐 **Post-Quantum Secure** — Built from genesis using post-quantum cryptographic primitives, protecting the network against future quantum attacks.
- ⚖️ **MEV-Resistant by Design** — Transactions remain encrypted until their execution order is finalized, preventing front-running and sandwich attacks.
- ⚡ **Sub-Second Finality** — Deterministic transaction finality in approximately **500 ms**.
- 🌐 **Trustless Cross-Chain Verification** — Native cryptographic finality certificates enable secure interoperability without custodial bridges.
- 🦀 **Rust Smart Contracts** — High-performance smart contracts executed with **Wasmtime**.
- 🚀 **Parallel Execution** — Built on **Block-STM** for high throughput and efficient transaction processing.
- 🗄️ **Efficient State Storage** — Powered by **Jellyfish Merkle Tree** and **RocksDB**.
- 🖥️ **Low Hardware Requirements** — Validators can operate on commodity hardware while maintaining protocol security.

---

## Architecture

| Component | Technology |
|-----------|------------|
| Network | Layer 1 |
| Consensus | Mysticeti DAG BFT |
| Finality | ~500 ms |
| Consensus Round | ~150 ms |
| Execution | Block-STM |
| Smart Contracts | Rust + Wasmtime |
| State Storage | Jellyfish Merkle Tree |
| Database | RocksDB |
| Cryptography | Post-Quantum |
| Signatures | FALCON-512 |
| Key Exchange | ML-KEM (Kyber-768) |
| Hash Functions | Poseidon2 + BLAKE3 |

---

## Protocol Principles

- Security designed for the post-quantum era
- Fair transaction ordering without MEV
- Deterministic low-latency finality
- Permissionless validator participation
- Trustless interoperability
- Modular and scalable architecture
- Developer-first tooling
- Enterprise-ready infrastructure

---

## Why Pryde?

Most blockchain networks optimize for one or two characteristics at the expense of others. Pryde brings together quantum-resistant security, encrypted transaction ordering, high-performance execution, and trustless interoperability into a unified protocol designed to remain secure and relevant for decades.
