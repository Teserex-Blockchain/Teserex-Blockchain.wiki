# Code Organization & Structure

### Folder Layout
```
teserex_blockchain2025/
├── blockchain.py                # Core blockchain logic: blocks, chain DB, mempool
├── wasm_runtime.py              # WASM integration (Wasmtime), host functions
├── teserex_node.py              # Flask server & routes, main entry
├── p2p_network.py               # STOMP-based P2P (optional)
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
│   ├── chain_db/               # RocksDB storage for blocks
│   ├── accounts/               # Account JSON files
│   └── data/temp/              # Example file for "buy_file"
├── contracts/
│   ├── buy_file_contract/      # Example Rust contract source
│   └── delayed_transfer_contract/
├── requirements.txt
├── setup.sh
└── config.yaml
```
### High-Level Roles
 `blockchain.py`:

 > Houses the `Blockchain` class with PoA mining, mempool, RocksDB logic, `get_balance()`, etc.

`wasm_runtime.py`:

>Uses Wasmtime to load & run `.wasm` smart contracts.

>Defines host functions (like `host_buy_file()`) that the WASM code calls to create on-chain transactions or read local files.

`teserex_node.py`:

>Main Flask routes for login, account creation, transaction sending, contract deployment, invocation, etc.

>Launches the node (`bc = Blockchain(...)`) and the web server.

`functions/`:

>Helper modules for generating new accounts (`ECC` keys), handling transaction creation logic, etc.

`dashboard_templates/`:

>HTML forms for users to create accounts, send transactions, deploy/invoke contracts, etc.

`contracts/`:

>Example Rust code for `buy_file_contract`, `delayed_transfer_contract`.
>After building (`cargo build --target wasm32-unknown-unknown`), the `.wasm` can be deployed to the chain.
