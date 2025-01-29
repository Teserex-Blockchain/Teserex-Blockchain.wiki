# Vision and Overview
**Teserex Blockchain** is an open-source, permissioned blockchain built to demonstrate:

* **Proof of Authority (PoA)** consensus with high throughput.
* **Hybrid on-/off-chain** data storage for account metadata and large files.
* **WASM Smart Contracts** (using Wasmtime) for custom logic.
* **Dashboard-driven user flow** for creating accounts, sending transactions, and deploying contracts.

### Why Teserex?

1. **Permissioned**, yet flexible: Built with Python for easier prototyping.
2. **PoA approach**: Reduces resource usage, ideal for small clusters or specialized networks (like Raspberry Pi).
3. **WASM-based**: Enabling cross-language smart contract development.
4. **Modular**: Swappable modules for networking (STOMP), storage (RocksDB), and EUTXO-like transactions.

### Current Goals

* Provide a **reference implementation** for a small-scale, locally hosted blockchain.
* Demonstrate a **simple mempool** and block creation with Merkle tree verification.
* Offer a **dashboard** that anyone can use to test core blockchain features.

### Who is this for?

* **Developers** learning to create or extend a blockchain.
* **Students** exploring PoA consensus or Raspberry Pi–based blockchains.
* **Anyone** who wants a minimal WASM contract setup in Python.
