# Teserex Blockchain: Complete Documentation

## Table of Contents

* [Introduction](#introduction)
* [System Architecture](#system-architecture)
* [High-Level Goals & Design Principles](#high-level-goals-design-principles)
* [Core Components](#core-components)
* [Data Flow & Transaction Lifecycle](#data-flow-transaction-lifecycle)
* [Smart Contracts & Host Functions](#smart-contracts-host-functions)
* [Consensus & Networking](#consensus-networking)
* [Where to Extend or Integrate](#where-to-extend-or-integrate)
* [Installation and Setup](#installation-setup)
* [Code Organization & Structure](#code-organization-structure)
* [Current Functionality & User Flow](#current-functionality-user-flow)
* [Security Measures](#security-measures)
* [API Calls](#api-calls)
* [Future Development](#future-development)
* [Bug Reporting](#bug-reporting)


## Introduction <a name="introduction"></a>

**Page Name:** Home (or Introduction)

### Vision and Overview

Teserex Blockchain is an open-source, permissioned blockchain built to demonstrate:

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


## System Architecture <a name="system-architecture"></a>

Below is a more detailed System Architecture overview—modeled for clarity and extensibility. It explains how Teserex’s PoA consensus, mempool, WASM runtime, and dashboard interact at a high level.

## High-Level Goals & Design Principles <a name="high-level-goals-design-principles"></a>

* **Modular & Educational:** Demonstrates how a blockchain’s components (mempool, block creation, PoA, WASM) fit together in a clear, Python-based codebase.
* **Encourages learning and prototyping** rather than production-level performance or security.
* **Proof of Authority (PoA):** Instead of CPU-intensive Proof of Work, Teserex automatically creates blocks at fixed time intervals.  In a multi-node setup, recognized “authorities” can take turns or be selected to propose blocks.
* **Flexible WASM Smart Contracts:** Using Wasmtime to let contracts be written in Rust, C, AssemblyScript, etc. “Host functions” (e.g., `host_buy_file()`) are exposed to the WASM module for on-chain transactions or file reads.
* **Simple Mempool:** Inbound transactions go into a Python list. When a block is mined, all mempool transactions are included, and the mempool is cleared.
* **Dashboard-Focused:** A Flask-based dashboard (plus JSON APIs) so end-users can create accounts, send transactions, deploy/invoke contracts, and see results in near real-time.


## Core Components <a name="core-components"></a>

* **`blockchain.py`**:
    * Blockchain class: Stores chain data in RocksDB (under `data/chain_db`).
    * Maintains a mempool (`self.mempool`) for pending transactions.
    * Has `mine_block()` for PoA mining—merges mempool TXs into a new block, updates `chain_height`.
    * Provides methods like `get_balance(did)`, `mint(...)`, etc.
* **`wasm_runtime.py`**:
    * Integrates Wasmtime to load and run `.wasm` contracts.
    * `deploy_contract(...)`: calculates a hash of `.wasm` bytes, stores them in RocksDB.
    * `execute_contract(...)`: instantiates the contract in Wasmtime, calls an exported function (e.g. `buy_file()`).
    * Exposes “host functions” such as `host_buy_file()`, `host_schedule_transfer()` for the contract to interact with on-chain logic.
* **`teserex_node.py` (Flask)**:
    * Launches the web server at `127.0.0.1:5000` by default.
    * Defines routes like `/create_account`, `/login`, `/send_transaction`, `/deploy_contract`, `/invoke_contract`, etc.
    * Maintains session-based logins for user DIDs.
* **`functions/`**: Helpers for transaction creation, account management, etc.  `transaction_function.py` generates transaction dicts with a unique `txid` and optional encryption.
* **`data/`**:
    * `chain_db/`: for RocksDB block storage.
    * `accounts/`: for user account JSON files.
    * `data/temp/`: can hold example files that contracts can reference or allow downloads for “purchased” items.
* **Optional `p2p_network.py`**: Illustrates how STOMP-based networking can broadcast blocks or transactions among multiple Teserex nodes. Currently a placeholder for more advanced multi-node setups.


## Data Flow & Transaction Lifecycle <a name="data-flow-transaction-lifecycle"></a>

* **User Interaction:** The user logs in or creates an account (DID + password). Accesses a dashboard or hits REST endpoints.
* **Creating a Transaction:** User calls `/send_transaction` with JSON `{ "receiver": "...", "amount": <int>, "message": "..." }`. The node uses `transaction_function.py` to create a TX dict with `txid`, adds it to `Blockchain.mempool`.
* **PoA Mining:** A background thread or loop in `Blockchain` (configured by `block_time_interval_seconds`) triggers `mine_block()`. This function: Reads all TXs from `self.mempool`. Forms a new `Block` that includes them, computing a Merkle root. Sets `previous_hash` to the last block’s `block_hash`. Stores the block in RocksDB and increments `chain_height`. Clears the mempool.
* **Viewing Balances:** The user can refresh `/dashboard` or call `get_balance(did)`. The node scans all blocks in the chain to sum inbound/outbound transactions for that DID.
* **Smart Contract Flow (WASM):** If the user calls `/deploy_contract`, `.wasm` bytes are hashed and stored in RocksDB. If the user invokes a function (e.g. `/invoke_contract`), `execute_contract` loads the code, sets up Wasmtime, calls the specified exported function, and runs any associated host functions (which may create transactions or record data).


## Smart Contracts & Host Functions <a name="smart-contracts-host-functions"></a>

* **Deploying a Contract:** `/deploy_contract` → node reads `.wasm` into memory, computes SHA-256 → stores in DB under `b'contract:' + hash`.
* **Invoking a Contract:** `/invoke_contract` with `{"contract_hash": "...", "function_name": "..."}` → loads the `.wasm`, instantiates in Wasmtime. The user’s DID (from the Flask session) is passed to the runtime, enabling contract logic that references the caller.
* **Key Host Functions:**
    * `host_buy_file()`: Creates a TX from the buyer’s DID to the seller’s DID (hard-coded or contract-specified). Marks the buyer as “purchased” so the user can later download the file.
    * `host_schedule_transfer()`: Sleeps or schedules a delayed transfer. Demonstrates scheduling logic in Python (though not a robust, production approach).


## Consensus & Networking <a name="consensus-networking"></a>

* **Proof of Authority (Single-Node):** Currently, a single node automatically mines blocks every X seconds. This is enough for local demos, Raspberry Pi clusters, or small development tests.
* **Multi-Node (Optional):** If multiple nodes are used, each must be recognized as an authority. `p2p_network.py` with STOMP can replicate blocks and transactions. Additional code changes would be required for a robust multi-authority selection process.

### Architecture Diagram (Conceptual)
```
+---------------------+        HTTP/JSON        +---------------------+
|  FLASK DASHBOARD   |------------------------|   EXTERNAL APPS   |
+---------+-----------+        calls        +----------+----------+
                 |                                        |
                 v                                        v
    +---------------------+                        +---------------------+
    | TESEREX_NODE.PY    |<----> P2P <---->|  OTHER NODES      |
    |  (Flask routes)   |  STOMP/TCP        |  (optional)      |
    +---------+-----------+                        +----------+----------+
                 |  calls
                 v
    +---------------------+    calls    +---------------------+
    | BLOCKCHAIN.PY       |<----------| WASM_RUNTIME.PY      |
    |  (PoA, mempool)   |            | (Host functions, etc.)|
    +---------+-----------+            +----------+------------+
                 |  R/W DB
                 v
    +---------------------+
    |   ROCKSDB STORE    |
    | (chain_db folder) |
    +---------------------+
```
    Flask: Provides all HTTP endpoints and a user-friendly dashboard.
    Blockchain: Manages blocks, chain height, PoA mining, and mempool.
    WASM Runtime: Executes .wasm contracts with host functions.
    RocksDB: Persists data for blocks, contracts, chain state.


## Where to Extend or Integrate <a name="where-to-extend-or-integrate"></a>

* **Production-Grade PoA:** You could implement a formal authority set, cryptographic node IDs, or BFT-like approaches.
* **Gas Tracking:** Expand “gas fee” logic to charge fees for transactions or contract calls and reward block producers.
* **Better Mempool:** Prioritize transactions by fee, limit block size, add mempool eviction, etc.
* **Memory-Safe Smart Contracts:** Allow passing strings or binary data from contracts back to the host environment robustly.
* **Security:** Rigorously validate transactions (prevent double-spends, check signatures). Add encryption at rest for block data.


## Installation and Setup <a name="installation-setup"></a>

**Page Name:** Installation

### Requirements

* Ubuntu 24.10 (tested on Raspberry Pi 5, 8GB RAM)
* Python 3.10+ recommended
* Rust (optional, if compiling WASM contracts from source)
* STOMP broker (optional, if you want multi-node messaging)

### Quick Steps

1. **Clone the Repository:**
    ```
    git clone [https://github.com/Teserex-Blockchain/Teserex-Blockchain.git](https://github.com/Teserex-Blockchain/Teserex-Blockchain.git)
    cd Teserex-Blockchain
    ```

2. **Set Up Python Environment:** We provide a `setup.sh` script to create a virtual environment and install dependencies:
    ```
    chmod +x setup.sh
    ./setup.sh
    ```
    This will:
    * Create `venv/`
    * Install packages from `requirements.txt` (Flask, RocksDict, Wasmtime, etc.)

3. **Run the Node:**
    ```
    source venv/bin/activate
    python teserex_node.py
    ```
    By default, it starts a local Flask server on `127.0.0.1:5000`. Visit `http://127.0.0.1:5000` in a browser.

### `requirements.txt`
```
Flask==2.2.5
pycryptodome==3.18.0
rocksdict==0.3.23
stomp.py==8.1.0
requests==2.31.0
PyYAML==6.0.2
wasmtime==0.33.0
cryptography==44.0.0
```

Make sure each library is installed. If any issues arise on ARM (Raspberry Pi), try upgrading or reinstalling with pip.


## Code Organization & Structure <a name="code-organization-structure"></a>

**Page Name:** Code-Structure

### Folder Layout
```
teserex_blockchain2025/
├── blockchain.py         # Core blockchain logic: blocks, chain DB, mempool
├── wasm_runtime.py       # WASM integration (Wasmtime), host functions
├── teserex_node.py       # Flask server & routes, main entry
├── p2p_network.py        # STOMP-based P2P (optional)
├── functions/
│   ├── account_creation_function.py
│   ├── account_management_function.py
│   └── transaction_function.py
├── dashboard_templates/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   └── ...
├── data/
│   ├── chain_db/         # RocksDB storage for blocks
│   ├── accounts/         # Account JSON files
│   └── data/temp/        # Example file for "buy_file"
├── contracts/
│   ├── buy_file_contract/  # Example Rust contract source
│   └── delayed_transfer_contract/
├── requirements.txt
├── setup.sh
└── config.yaml
```

### High-Level Roles

* **`blockchain.py`**: Houses the `Blockchain` class with PoA mining, mempool, RocksDB logic, `get_balance()`, etc.
* **`wasm_runtime.py`**: Uses Wasmtime to load & run `.wasm` smart contracts. Defines host functions (like `host_buy_file()`) for contract calls.
* **`teserex_node.py`**: Main Flask routes for login, account creation, transaction sending, contract deployment/invocation, etc. Launches the node (`bc = Blockchain(...)`) and the web server.
* **`functions/`**: Helper modules for generating accounts (ECC keys), transaction creation, etc.
* **`dashboard_templates/`**: HTML templates for the Flask dashboard.
* **`contracts/`**: Example Rust contracts (e.g., `buy_file_contract`, `delayed_transfer_contract`).


## Current Functionality & User Flow <a name="current-functionality-user-flow"></a>

**Page Name:** Current-Functionality

### Core Features

* **PoA Mining:** A background thread mines a new block every `block_time_interval_seconds` (from `config.yaml`), even if no transactions exist. Mempool transactions are placed in each new block, generating a proper Merkle root.
* **Transactions & Mempool:** `create_transaction(...)` function appends new TXs to `self.mempool`. During `mine_block()`, all mempool TXs are included in the new block. The mempool is then cleared.
* **EUTXO-like Model:** Simplified approach referencing inputs & outputs, dynamic gas fee, etc.
* **WASM Smart Contracts:** Written in Rust or another language, compiled to `.wasm`. Deployed by storing `.wasm` bytes in RocksDB, keyed by a contract hash. Invoked with `/invoke_contract`, which runs the exported function in Wasmtime.
* **Dashboard:** Login with DID + password. See your balance & transaction history. Send transactions to another DID. Deploy or invoke a `.wasm` contract. Download a file if your DID purchased it via a contract.

### Example User Flow (Sending Tokens)

1. Create an account → yields a DID like `did:teserex:089583d9-....`
2. Login → see your balance = 0.
3. Mint tokens to your DID or have a friend send you some. Wait for the next block to confirm.
4. Send Transaction to a friend’s DID. Next block confirms it. Your friend’s balance updates.

### Example User Flow (Buy File Contract)

1. Deploy the `buy_file_contract.wasm`.
2. Invoke function `buy_file()`: The host function `host_buy_file` creates a transaction from your DID to a seller’s DID (e.g., `did:teserex:222`). It also logs the file content or marks you as “purchased.”
3. Block Confirmation: The next block includes that transaction, deducting tokens from your account.
4. Download: You can now access a route that checks if your DID is in `purchased_files`, returning the file if so.


## Security Measures <a name="security-measures"></a>

* ECC keys for user accounts (via `pycryptodome`).
* RocksDB for fast, local block storage.
* AES encryption for transaction messages.
* PoA restricted to authorized nodes (in config).
* Currently a demo system; does not claim advanced consensus safety for production.


## API Calls <a name="api-calls"></a>

**Page Name:** API-Reference

Though the dashboard uses forms, Teserex also supports JSON-based API calls so external applications can integrate. Major endpoints:

* **`POST /create_account`**: Creates a new DID + key pair.
    ```json
    {
      "name": "...",
      "email": "...",
      "password": "..."
    }
    ```

* **`POST /login`**: Sets a session with your DID if password matches.

* **`GET /dashboard`**: Returns the HTML dashboard (balance, transaction history).

* **`POST /send_transaction`**:
    ```json
    {
      "receiver": "...",
      "amount": 10,
      "message": "hello"
    }
    ```
    Creates a TX in mempool with sender = the DID in session.

* **`POST /mint`**:
    ```json
    {
      "to_did": "...",
      "amount": 50
    }
    ```
    Enqueues a mint transaction for next block.

* **`GET /blocks`**: Returns JSON array of all blocks in the chain.

* **`POST /deploy_contract`**:
    ```json
    {
      "contract_path": "contracts/buy_file_contract.wasm",
      "contract_name": "buy_file_contract"
    }
    ```
    Reads `.wasm` bytes, stores them in RocksDB, returns `{"contract_hash": "..."}`.

* **`POST /invoke_contract`**:
    ```json
    {
      "contract_hash": "...",
      "function_name": "..."
    }
    ```
    Runs the exported function in the WASM. Passes your DID as the “buyer” for host calls like `host_buy_file`.

* **`GET /download_file`**: Returns `2025_jan_14.txt` if your DID is recognized in `purchased_files`.

* **`GET /search_tx?txid=...`**: Searches all blocks for a transaction with matching `txid`, returns JSON or 404.


## Future Development <a name="future-development"></a>

**Page Name:** Future-Development

* **Advanced Security:**
    * **Permissioned Node Registry:** On-chain list of authorized PoA block producers. Each node must sign with a valid registry signature.
    * **Gas Metering in WASM:** Use Wasmtime “fuel” or a metering pass to prevent infinite loops, charge real fees.
    * **Memory-safe Smart Contracts:** Expand the host environment to handle string pointers, returning data from the contract.
    * **Encryption at Rest:** Possibly store block data encrypted or leverage OS-level encryption (e.g., LUKS).

* **Additional Features:**
    * Role-based Access for minted tokens.
    * Multiple contract instances referencing each other.
    * IPFS integration for large file references.

* **Feature Refinement:**
    * Better transaction validation (UTXO checks, double-spend logic).
    * Multi-threaded or multi-process node architecture.
    * DTN / Satellite networking (original Teserex concept) for remote or offline environments.


## Bug Reporting <a name="bug-reporting"></a>

**Page Name:** Bug-Reporting

We have a dedicated bug reporting tool. Please:

1. Open an Issue in the GitHub repo with `[Bug]` in the title.
2. Provide:
    * Steps to reproduce (clear and minimal).
    * Log outputs (copy from terminal).
    * System environment (Python version, OS version, etc.).
3. Or use the external bug tracker link (if provided).

We welcome bug reports, feature requests, or clarifications regarding Teserex’s PoA approach, WASM usage, or front-end dashboard.

### Questions or Contributions

Open an Issue or Pull Request on our GitHub. We accept improvements to security, clarity, new WASM host calls, etc.