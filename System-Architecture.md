## File structure

`teserex_blockchain/`

`├── blockchain.py            # Main blockchain implementation`

`├── functions/               # Directory for functions`

`│   ├── account_creation_function.py`
`│   ├── account_management_function.py`
`│   ├── transaction_function.py`

`├── contracts/               # Directory for smart contracts`

`├── cert.pem                 # SSL Certificate`

`├── key.pem                  # SSL Key`

`├── requirements.txt         # Dependencies`

`├── setup.sh                 # Installation script`


## Database: 
RocksDB with a Merkle tree and encryption at rest is a good choice for performance and security. No major changes needed here.

## Consensus (Proof of Authority - PoA):
### Validators:
Randomly selecting authorizing nodes from a pool approved by governance.
### Governance:
Governance model for approving authorizing nodes

![image](https://github.com/user-attachments/assets/239daa81-c51d-4872-ade4-25b322e3db44)
![image](https://github.com/user-attachments/assets/4117a52f-e5ca-4cf9-9f1c-9d4f1325db03)

## Accounts:

Design: Permissioned accounts stored on-chain.

## Network:

Design: P2P, gossip protocol, encryption in transit (SSI).

## Transactions:

Design: UTXO model.

## Smart Contracts:

Design: Wasm.