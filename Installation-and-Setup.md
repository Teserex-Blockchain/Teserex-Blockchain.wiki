# Installation and Setup

### Requirements
* Ubuntu 24.10 (tested on Raspberry Pi 5, 8GB RAM)
* Python 3.10+ recommended
* Rust (optional, if compiling WASM contracts from source)
* STOMP broker (optional, if you want multi-node messaging)

### Quick Steps

1. **Clone the Repository**

`git clone https://github.com/Teserex-Blockchain/Teserex-Blockchain.git`

`cd Teserex-Blockchain`

2. **Set Up Python Environment**

We provide a `setup.sh` script to create a virtual environment and install dependencies:

`chmod +x setup.sh`
`./setup.sh`

This will:

* Create `venv/`
* Install packages from `requirements.txt` (Flask, RocksDict, Wasmtime, etc.)

3. Check requirements.txt

```
Flask==2.2.5
rocksdict==0.3.23
stomp.py==8.1.0
requests==2.31.0
PyYAML==6.0.2
wasmer==1.1.0
wasmtime==29.0.0
maturin==1.8.1
pytest==8.3.4
pycryptodome==3.21.0
```
Make sure each library is installed. If any issues arise on ARM (Raspberry Pi), try upgrading or reinstalling with `pip`.

4. Test if the Blockchain Installation was Successful 

`source venv/bin/activate`

`pytest tests`

The result will show if the blockchain is able to run. 
_Note: running this command clears the resets the ledger and accounts_

5. Run the Node

`source venv/bin/activate`

`python teserex_node.py`

By default, it starts a local Flask server on `127.0.0.1:5000`. Visit `http://127.0.0.1:5000` in a browser.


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
