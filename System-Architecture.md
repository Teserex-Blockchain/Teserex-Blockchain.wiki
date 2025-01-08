# Teserex Blockchain Functional Requirements
_Version 00.01.00_
## 1. Project Overview
The Teserex Blockchain is a privacy preserving permissioned blockchain engineered to provide secure, scalable, and flexible solutions for decentralized applications (dApps). Designed for enterprise-level applications and private networks, it emphasizes data privacy, smart contract execution, and role-based access control (RBAC). Teserex employs a Proof of Authority (PoA) consensus mechanism, ensuring only authorized validators can produce new blocks, while utilizing cutting-edge technologies for data storage, transaction verification, and secure peer-to-peer communication.
Teserex supports a robust peer-to-peer (P2P) network architecture, enabling secure communication, data integrity, and efficient transaction processing. It incorporates Merkle tree structures for transaction verification, RocksDB (using RocksDict for Python) for high-performance data storage, and WebAssembly (WASM) for flexible smart contract execution. With its modular architecture, Teserex accommodates various types of nodes—validator nodes, full nodes, and lite nodes—each tailored for specific roles to ensure network scalability and efficiency.
## 1.1 System Architecture
**Core Components**
### Blockchain Layer:

**_Function:_** The heart of the Teserex system, responsible for block creation, transaction validation, and enforcing the consensus protocol. It ensures blockchain immutability by cryptographically linking blocks via hashes. The PoA mechanism restricts block production to authorized validators, ensuring trust in the network.

**Technologies:**

Implements the Proof of Authority (PoA) consensus mechanism.
Utilizes Merkle trees for efficient transaction verification, ensuring that each block contains verifiable transaction histories without compromising data integrity.
RocksDB-based data storage through RocksDict for blocks, transactions, and smart contract states.

### Network Layer:

**_Function:_** Manages peer-to-peer communications within the network, facilitating node discovery, connection management, and synchronization. It ensures that blocks, transactions, and other critical data are efficiently distributed across the network.

**Technologies:**

Gossip-based messaging protocol for efficient block and transaction dissemination.
Dynamic peer management with active peer monitoring and configurable peer limits.
Implements heartbeat mechanisms to track active peers and remove inactive ones.
Supports synchronization with peers, syncing blockchain data and transactions.

### Data Storage Layer:

**_Function:_** Responsible for securely storing all blockchain data, including blocks, transactions, accounts, and smart contract states. This layer ensures high-performance access to data while scaling to handle large data volumes across distributed nodes.

**Technologies:**

RocksDB is the primary database used through the RocksDict Python wrapper, providing low-latency data access and high-performance storage for blockchain data, including blocks, transactions, accounts, and nodes.

Efficient management of blockchain state and transaction histories using RocksDict, ensuring that data is quickly retrievable across the network.

### Smart Contract Layer:

**_Function:_** Provides infrastructure for deploying, executing, and managing smart contracts. This layer supports WebAssembly (WASM) as the smart contract execution environment, ensuring high performance and flexibility for dApp developers.

**Technologies:**

_WASM_ execution for smart contracts, providing language-agnostic support.
Smart contract execution is managed via the SmartContractManager, which handles state persistence using RocksDict for secure storage.

### API Layer:

**_Function:_** Exposes a RESTful API for interacting with the blockchain, enabling external applications and services to manage accounts, process transactions, handle nodes, and interact with smart contracts.

**Technologies:**

Built with Flask for handling API requests, ensuring efficient, secure communication.
Includes rate limiting to prevent abuse of resources and ensure fair usage across all users.

**Key Features**
### Proof of Authority (PoA):

**_Function:_** Ensures only authorized validator nodes can produce new blocks, enhancing network security and governance. PoA is particularly suited for permissioned networks, where trust is established through validator credentials.

**_Security:_** Validators are rigorously authenticated, ensuring unauthorized nodes cannot disrupt the network. Only nodes assigned the "validator" role are allowed to participate in block production.

**_Consensus:_** PoA guarantees high throughput and low-latency block production, making it ideal for private and enterprise networks.

### Smart Contracts:

**_Function:_** Supports the deployment and execution of smart contracts directly on-chain. Smart contracts enable complex business logic to run autonomously without third-party intervention.

**_Flexibility:_** Supports WebAssembly (WASM)-based contracts, providing performance benefits and language flexibility. Developers can deploy contracts in various languages supported by WASM (e.g., Rust, C, Go), making the platform versatile for various dApps.

**_Integration:_** Smart contract state changes are securely persisted on-chain using RocksDict and are reflected in the blockchain's state.

### Encrypted Messaging:

**_Function:_** Teserex offers secure message transmission within transactions. Users can include confidential information in transactions, which can be encrypted using a custom or auto-generated encryption key.

**_Privacy:_** Data confidentiality is maintained by encrypting transaction messages with Fernet encryption, ensuring only authorized recipients can access sensitive data.

### Node and Account Management:

**_Function:_** Teserex includes robust tools for managing blockchain entities such as nodes and accounts. It provides APIs for creating accounts, managing balances, registering nodes, and assigning roles and permissions.

**_Control:_** Admins can finely manage who participates in the network and assign appropriate roles (e.g., validator, lite node, user), ensuring the blockchain remains secure and properly governed.

**_Permission Management:_** Role-based access control (RBAC) ensures that entities can only perform actions for which they have the proper authorization. The PermissionManager component tracks roles and permissions for nodes and accounts, ensuring secure interactions within the network.

### Data Privacy and Integrity:

**_Function:_** Teserex employs Merkle trees for transaction verification, ensuring data integrity while maintaining confidentiality. Only authorized entities can view specific data within the blockchain, preventing unauthorized access to sensitive information.

**_Integrity:_** Merkle trees enable efficient verification of transactions without exposing the entire transaction set. This ensures that data remains secure while still providing the necessary transparency for validation.

**Selective Visibility:** The PermissionManager allows organizations to control who can view or interact with certain data, ensuring that sensitive business information remains confidential within the network.

### Rate Limiting:

**_Function:_** To prevent abuse, Teserex employs rate limiting on transaction creation, ensuring that each account can only create a limited number of transactions per minute. This prevents spam and DoS attacks while ensuring fair access to the network.

**_Configuration:_** The rate limit can be adjusted via configuration settings (e.g., RATE_LIMIT_PER_MINUTE in the Config class), allowing network administrators to set appropriate limits based on network traffic and performance.

# 2. Project Structure
## 2.1 Key Considerations for the Project Structure
**Modularization:**

### Core Blockchain:

**_Purpose:_** Encapsulates the fundamental blockchain functionalities such as block creation, transaction validation, and consensus mechanism implementation.
**_Files:_**
`blockchain/blockchain.py`: Manages the blockchain ledger, including blocks, transactions, and the Proof of Authority (PoA) consensus.

`blockchain/genesis.py`: Handles the creation, loading, and management of the genesis block, ensuring all nodes start from a consistent state. Integrates with RocksDict to persist the genesis block.

`blockchain/merkle_tree.py`: Manages Merkle trees for transaction verification and efficient integrity checks of the blockchain data.

### Networking:

**_Purpose:_** Segregates the peer-to-peer (P2P) networking logic, enabling clear separation of network communication from other blockchain functionalities.

**_Files:_**

`blockchain/network.py`: Implements the P2P network, managing peer discovery, data propagation, network synchronization, and peer monitoring.

Implements dynamic peer management, using heartbeat mechanisms and peer sync intervals to monitor active peers and remove inactive ones.

**_Configuration:_** Network-specific settings are centralized in `config/settings.py` to facilitate easy adjustments for different deployment environments.

### Smart Contracts:

**_Purpose:_** Isolates smart contract handling to provide a dedicated environment for deployment, execution, and management of contracts.

**_Files:_**

`blockchain/contracts.py`: Manages WebAssembly (WASM) smart contracts, focusing on compiling, deploying, and executing them.

The SmartContractManager is responsible for managing WASM contract execution and state persistence using RocksDict.

**_Directory:_** The data/contracts/ directory stores actual contract files, organized for easy access and deployment.

### Data Organization:

**_Purpose:_** Structures the data/ directory to logically separate different types of blockchain data, improving data management, backup procedures, and security.

**_Subdirectories:_**

`accounts/`: Stores data related to user accounts, including balances, roles, and account-specific metadata.

`blocks/`: Contains blockchain blocks, each representing a ledger of transactions.

`nodes/`: Stores node-related data, including registration, validation, and authentication.

`transactions/`: Dedicated to storing transaction data, including receipts, metadata, and encrypted messages.

`logs/`: Logs various activities (e.g., P2P networking, server events, smart contract execution), aiding debugging and system monitoring.

_genesis_block.json_: The genesis block file that ensures all nodes start from a shared state.

_peers.json_: Stores peer connection data, allowing the network to track and manage active nodes. Integrated with RocksDict for peer persistence.

### Server and API:

**_Purpose:_** Separates core server functionality from the API routing logic, ensuring server operations and API endpoints can evolve independently.

**_Files:_**

`server.py`: Manages server logic, handling API requests, initiating blockchain operations, managing node registration, account creation, and network interactions.

**_API Layer_**: Exposes RESTful APIs that external applications can use to interact with the blockchain, including account management, transactions, block retrieval, contract execution, and permission management. Built with Flask and includes rate limiting to prevent abuse.

### Testing:

**_Purpose:_** Organizes unit and integration tests in the tests/ directory to ensure comprehensive test coverage across all critical components.

**_Subdirectories:_**

**_Unit Tests:_** Verifies the functionality of individual modules (e.g., `test_blockchain.py, test_accounts.py`).

**Integration Tests:** Ensures that different components (e.g., blockchain, smart contracts, and accounts) work together seamlessly (e.g., test_smartcontracts.py).

### Documentation:

**_Purpose:_** Centralizes all documentation in the docs/ directory, maintaining a clear and accessible record of the project’s structure, functionality, and API.

**_Files:_**

_README.md_: Provides an overview of the project, setup instructions, and key details for developers.

_API_DOCS.md_: Offers detailed documentation on the available API endpoints, including usage examples, authentication requirements, and expected responses.

_documentation.txt_: Contains in-depth explanations of the blockchain components, usage guidelines, and troubleshooting tips.

### Configuration:

**_Purpose: _**The config/ directory stores configuration files that control blockchain settings, making it easy to manage and adjust configurations in isolation.

**_Files:_**

`settings.py`: Centralizes configuration options (e.g., server IP, ports, network settings, smart contract parameters, and rate limits) for easy maintenance and deployment.

`setup.sh`: Automates the setup process, including setting up virtual environments, installing necessary packages (e.g., RocksDB, Python dependencies), and configuring blockchain settings.

`requirements.txt`: Lists required Python packages to ensure consistent dependencies across all environments.

## 2.2 Key Benefits of the Project Structure:
### Scalability:
The modular structure allows new features or components to be added with minimal disruption to existing functionality. Each module can be extended independently, supporting the platform's long-term scalability. For instance, the SmartContractManager and NetworkManager modules can be enhanced or swapped out without affecting other parts of the system.
### Maintainability:
The clear separation of concerns simplifies managing, debugging, and extending the codebase. Each module is self-contained, allowing quick identification of issues and focused modifications without affecting other parts of the system. For example, RocksDict handles data storage across the blockchain, making it easier to debug and scale.
### Collaboration:
The organized and consistent project structure enhances team collaboration. Developers can easily navigate the project, understand module interdependencies, and focus on specific areas without needing to understand the entire system. Clear separation of modules like P2P networking and smart contracts ensures specialized teams can work independently.
### Testing and Deployment:
The modular design makes testing easier by isolating unit and integration tests in a dedicated structure. This simplifies deployment and allows specific parts of the system to be tested and deployed independently, improving reliability. The setup.sh script ensures the consistency of environments across different deployment setups.

## 2.3 Blockchain Folder Structure:
(Same structure as provided, ensuring logical separation between blockchain components like blocks, accounts, nodes, transactions, etc., and the use of RocksDict for efficient data storage and retrieval.)
```
/darkstar
|-- data/                      # Folder for storing blockchain data (e.g., LevelDB databases, logs)
|   |-- accounts/              # Account-specific data
|   |-- nodes/                 # Node-specific data
|   |-- blocks/                # Block data and chain storage
|   |-- contracts/             # Smart contract storage
|   |-- transactions/          # Transaction and receipt specific data
|   |-- logs/                  # Logs for various services (e.g., P2P network, server)
|   |-- keys.db                # LevelDB keys files
|   |-- genesis_block.json     # Genesis block
|   |-- peers.json             # Peer addresses
|-- venv/                      # Virtual environment containing dependencies
|-- blockchain/                # Core blockchain components
|   |-- __init__.py
|   |-- blockchain.py          # Core blockchain functionality (e.g., consensus)
|   |-- genesis.py             # Genesis block creation and management
|   |-- database.py		   # Manages all python scripts and storage/retrieval of data
|   |-- inventory.py           # Manages the data structures available on specific nodes  
|   |-- node.py                # Node management and security
|   |-- account.py             # Account management and security
|   |-- contracts.py           # Smart contract functionalities (e.g., compiling and deployment)
|   |-- permission.py          # Permission management (similar to Linux user management)
|   |-- transaction.py         # Manages how transactions are handled (e.g., mint, send)
|   |-- network.py             # P2P network and gossip protocol
|   |-- merkle_tree.py         # Data structure that enables verification of large data sets
|   |-- server.py              # Server which runs the virtual environment and the blockchain
|-- config/                    # Configuration files
|   |-- settings.py            # Configuration for the blockchain server (e.g., Server IP address)
|   |-- setup.sh               # Automatic setup script for installing dependencies
|   |-- requirements.txt       # Document listing dependencies needed for the environment 
|-- docs/                      # Documentation and help files
|   |-- documentation.txt      # Help file with documentation on using the blockchain
|   |-- README.md              # Project overview and setup instructions
|   |-- API_DOCS.md            # API documentation
|-- tests/                     # Unit and integration tests
|   |-- test_blockchain.py     # Tests for blockchain functionality
|   |-- test_accounts.py       # Tests for account management
|   |-- test_smartcontracts.py # Tests for smart contract functionality
|-- tx.sh                      # Shell script for interacting with the blockchain on command line
|-- LICENSE                    # License file
|-- .gitignore                 # Git ignore file
```
# 3. Component Function & Details
## 3.1 Blockchain Core `(blockchain/blockchain.py)`
### Functionality:

The `blockchain.py` file manages the core blockchain ledger, including the validation and addition of blocks to the chain. It implements the Proof of Authority (PoA) consensus mechanism, manages transactions, handles block propagation, and maintains the integrity and security of the blockchain.

### Interfaces:

`add_block(block)`: Adds a validated block to the blockchain.

`validate_block(block)`: Validates a block before it is added to the chain.

`add_transaction(transaction)`: Adds a transaction to the transaction pool for inclusion in the next block.

`calculate_gas_fee(transaction, message_length)`: Calculates the gas fee for a transaction based on the transaction amount and message length.

`proof_of_authority(node_address)`: Implements the Proof of Authority (PoA) consensus mechanism, allowing authorized nodes to produce new blocks.

`sync_chain()`: Synchronizes the blockchain with peers in the network.

`unlock_database(password)`: Unlocks the database using a password, essential for accessing encrypted data in RocksDict.

### Interactions:

**API Layer:** Receives new transactions and blocks from the API layer.

**P2P Network:** Communicates with the network layer for block and transaction propagation.

**Consensus Mechanism:** Implements PoA for secure block creation by validator nodes.

**Data Storage:** Manages data persistence through RocksDict, ensuring that blockchain data is securely stored and retrievable.

### Security:

**Encryption:** Sensitive data, such as account keys, is encrypted using Scrypt key derivation and Fernet encryption.

**Block Validation:** Blocks are validated to ensure they conform to the blockchain’s rules before being added to the chain.

**Database Locking:** The database is securely unlocked using cryptographic methods to prevent unauthorized access.

### Structure:

**Database Management:** Uses RocksDict for high-performance, key-value store-based data management. Blocks, transactions, and state information are stored in a RocksDB-backed format, improving performance and handling large datasets efficiently.

## 3.2 Genesis Block Management (blockchain/genesis.py)
### Functionality:
The `genesis.py` file handles the creation, loading, and management of the genesis block, which serves as the foundational block of the blockchain. It ensures that all nodes start with the same initial block, maintaining consistency across the network.
### Interfaces:
`create_genesis_block(network_id, block_time, gas_fee_multiplier)`: Creates the genesis block with specified parameters.

`edit_genesis_block(...)`: Edits the existing genesis block, allowing changes to parameters like network ID, block time, and gas fee multiplier.

`load_genesis_block()`: Loads the genesis block from storage during the blockchain's initialization.
### Interactions:
**Blockchain Initialization:** The genesis block is essential for starting the blockchain and ensuring all nodes have a consistent starting point.

**Node Synchronization:** All nodes reference the genesis block to validate their chain against the network.

### Security:
**Immutable Starting Point:** The genesis block is immutable once created, ensuring that all nodes agree on the initial state of the blockchain.

**Hashing:** The block’s data is hashed to ensure integrity and prevent tampering.
### Structure:

**Genesis Block File**: Stored as genesis_block.json in the data directory, this file is critical for initializing the blockchain across all nodes.

## 3.3 Node Management (blockchain/node.py)
### Functionality:
The `node.py` file manages the creation, registration, and authentication of nodes within the blockchain network. It supports different node types, including full nodes, validator nodes, and lite nodes, each with distinct roles and permissions.

### Interfaces:
`create_node(node_type, password, name)`: Creates a new node with the specified type (validator or lite), password, and name.

`register_node(identifier, node_type, password)`: Registers an existing node, authenticating it against the network.

`list_nodes()`: Lists all nodes currently registered in the network.

`get_node(identifier)`: Retrieves a node's details using its identifier (address, name, or number).

`add_validator_node(address)`: Adds a node to the list of validators.

`add_lite_node(address)`: Adds a node to the list of lite nodes.

`is_authorized_node(address)`: Checks if a node is authorized to participate in consensus.

### Interactions:

**Blockchain Integration:** Nodes interact with the blockchain core to validate and propose new blocks.

**P2P Network:** Nodes communicate with other peers in the network to propagate transactions and blocks.

### Node Types:

**Full Node:** Stores the entire blockchain and participates in transaction validation and block propagation.

**Validator Node:** Authorized to produce new blocks under the PoA consensus.

**Lite Node:** Maintains only essential blockchain data and participates in network operations without storing the entire blockchain.

### Security:

**Key Generation and Encryption**: Node keys are generated using Scrypt and are securely stored with Fernet encryption.

**Node Authentication:** Nodes are authenticated before they can participate in the network, ensuring only authorized nodes can contribute to consensus.

### Structure:

**Node Data:** Node data, including validation status and other attributes, are stored securely using RocksDict, ensuring efficient access and modification.

## 3.4 Account Management (`blockchain/account.py`)

### Functionality:

The `account.py` file is responsible for managing user accounts on the blockchain, including account creation, balance tracking, and authentication. Accounts are fundamental to performing transactions and interacting with smart contracts.

### Interfaces:

`create_account(password, name, org_id)`: Creates a new account with a specified password and name, ensuring that account names are unique.

`get_account(identifier)`: Retrieves account details using the account’s ID, name, or number.

`list_accounts()`: Lists all accounts stored on the blockchain.

`generate_key(password)`: Generates a cryptographic key for the account based on the provided password.

`get_transaction_count(account_id)`: Returns the total number of transactions by the account.

### Interactions:

**Transaction Management:** Accounts interact with the transaction manager to send and receive tokens.

**Permission Management:** Account permissions are managed through the permission manager, determining what actions an account can perform.

### Security:

**Key Encryption:** Account keys are securely generated using Scrypt and encrypted using Fernet encryption.

**Unique Identification:** Each account is uniquely identified by a UUID, ensuring no two accounts share the same ID.

### Structure:

**Account Data:** Account data, including balances and keys, are securely stored in RocksDict, ensuring fast retrieval and robust security.

## 3.5 Smart Contract Management (`blockchain/contract.py`)
### Functionality:
The `contract.py` file manages the deployment, execution, and state management of smart contracts on the blockchain. It supports WebAssembly (WASM) smart contracts, allowing for high-performance and flexible contract execution.

### Interfaces:

`deploy_contract(contract_code, ...args)`: Deploys a new smart contract to the blockchain.

`execute_function(function_name, *args)`: Executes a specified function within a deployed smart contract.

`save_state(key, value)`: Saves the state of a smart contract to persistent storage.

`load_state(key)`: Loads the state of a smart contract from persistent storage.

`estimate_gas_fee(function_name, *args)`: Estimates the gas fee for contract execution.

### Interactions:

**Blockchain Integration:** Smart contracts interact with the blockchain core for contract deployment and execution.

**Transaction Management:** Contracts are involved in transactions and can modify account balances and states.

### Security:
**Permission Checking:** Permission checks ensure that only authorized entities can execute smart contract functions.

**State Management:** Contract state is securely stored in RocksDict, ensuring that changes are persistent and retrievable.

### Structure:

**Smart Contract Data:** Contract data and execution logs are stored securely using RocksDict, ensuring reliable access and security for contract states.

## 3.6 Permission Management (blockchain/permission.py)

### Functionality:

The `permission.py` file manages permissions and roles within the blockchain, ensuring that access controls are enforced across accounts, nodes, and contracts.

### Interfaces:

`add_permission(entity_id, permission)`: Assigns a specific permission to an account or node.

`check_permission(entity_id, permission)`: Verifies whether an account or node has the specified permission.

`remove_permission(entity_id, permission)`: Removes a permission from an account or node.

`assign_role(entity_id, role)`: Assigns a predefined role to an account or node, automatically granting relevant permissions.

`get_permissions(entity_id)`: Retrieves all permissions associated with an account or node.

### Interactions:

**Account and Node Management:** Permissions determine what actions an account or node can perform.

**Smart Contracts:** Permissions can be dynamically managed through smart contracts.

### Security:

**Role-Based Access Control (RBAC):** Permissions are managed via RBAC, ensuring that users and nodes are restricted to authorized actions.

**Persistent Storage:** Permissions are securely stored in RocksDict, ensuring they are always retrievable and consistent.

### Structure:

**Permissions Data:** Permissions data is stored as JSON in RocksDict, allowing fast access and reliable storage.

## 3.7 Merkle Tree Implementation (`blockchain/merkle_tree.py`)
### Functionality:

The `merkle_tree.py` file implements a Merkle tree, a data structure used for efficient and secure verification of large data sets, such as transactions in the blockchain.

### Interfaces:

`calculate_merkle_root(transactions)`: Calculates the Merkle root for a set of transactions.

`generate_merkle_proof(transaction)`: Generates a proof of inclusion for a specific transaction.

`verify_merkle_proof(transaction, proof, merkle_root)`: Verifies a Merkle proof against a Merkle root.

## Interactions:

**Blockchain Core:** The Merkle root is used in block headers to ensure the integrity of transactions.

**Transaction Verification:** Merkle proofs allow efficient verification of transaction inclusion without needing access to the entire blockchain.

### Security:

**Data Integrity:** The Merkle tree ensures any modification to transaction data will change the Merkle root, making tampering evident.

**Efficient Verification:** Merkle proofs allow for verification of transactions with minimal data exposure.

### Structure:

**Merkle Tree:** The Merkle tree is dynamically constructed from the list of transactions, with each leaf node representing a hashed transaction.

## 3.8 P2P Network and Gossip Protocol (`blockchain/network.py`)

### Functionality:

The `network.py` file manages the peer-to-peer (P2P) networking for the blockchain, including node communication, data propagation, and network resilience through a gossip protocol.

## Interfaces:

`broadcast_message(message)`: Sends a message to all connected peers.

`handle_incoming_message(message, client_socket)`: Processes incoming messages from peers.

`accept_peers()`: Accepts incoming peer connections and manages the peer list.

`sync_peers()`: Synchronizes blockchain data with peers.

`add_peer(peer_address)`: Adds a new peer to the network.

`remove_peer(peer_address)`: Removes a peer from the network.

### Interactions:

**Node Management:** Nodes use the P2P network to communicate, synchronize, and maintain the integrity of the blockchain.

**Blockchain Synchronization:** Nodes exchange blocks and transactions to keep the blockchain consistent.

### Security:

`Genesis Block Verification:` Nodes verify peers use the same genesis block to prevent network partitioning or tampering.

`Active Peer Monitoring:` The network regularly checks the status of peers to ensure they are active and responsive.

### Structure:

**Peer Data:** Peer data is securely stored in RocksDict, ensuring the network can re-establish connections after restarts.

## 3.9 Transaction Management (`blockchain/transaction.py`)
### Functionality:

The `transaction.py` file handles the creation, validation, and processing of transactions within the blockchain. It also manages transaction receipts and the inclusion of transactions in blocks.

### Interfaces:

`create_transaction(sender, recipient, amount, message=None, encryption_key=None)`: Creates a new transaction and adds it to the transaction pool.

`mint(identifier, amount)`: Mints new tokens and creates a transaction receipt.

`get_transaction(transaction_hash)`: Retrieves transaction details using its hash.

`calculate_gas_fee(transaction, message_length)`: Estimates the gas fee based on the transaction size and complexity.

`get_transaction_history(account_id, limit)`: Retrieves the transaction history for an account.

### Interactions:

**Account Management:** Interacts with accounts to update balances and validate transactions.

**Blockchain Core:** Validated transactions are added to the blockchain and included in blocks.

**P2P Network:** Transactions are broadcast to peers for validation and inclusion in new blocks.

### Security:

**Transaction Validation:** Transactions are validated to ensure authorization, proper signing, and sufficient balance.

**Encrypted Messaging:** Messages within transactions can be encrypted using provided or auto-generated keys, ensuring privacy.

### Structure:

**Transaction Data:** Transactions and receipts are securely stored using RocksDict, ensuring a verifiable record of blockchain activity.

## 3.10 Smart Contract Execution and State Management (`blockchain/contract.py`)
### Functionality:

The `contract.py` file manages smart contract deployment, execution, and state persistence. It focuses on WebAssembly (WASM) smart contracts, allowing the blockchain to interact with contracts securely and efficiently.

### Interfaces:

`deploy_contract(contract_code, ...args)`: Deploys a new smart contract to the blockchain.

`execute_function(function_name, *args)`: Executes a specified function within a smart contract.

`save_state(key, value)`: Saves the state of a smart contract using RocksDict.

`load_state(key)`: Loads the state of a smart contract from RocksDict.

`estimate_gas_fee(operation_count)`: Estimates the gas fee for executing a contract function.

### Interactions:

**Blockchain Core:** Smart contracts interact with the blockchain core for state changes and recording execution results.

**Account Management:** Contracts can query and modify account states as part of their execution.

**Transaction Management:** Contracts can participate in transactions, affecting balances and state.

### Security:

**Permission Checking:** Ensures that only authorized entities can execute sensitive contract functions.

**State Persistence:** Contract states are securely stored in RocksDict, ensuring consistency and tamper resistance.

### Structure:

**Smart Contract Data:** Contract state and execution data are securely stored in RocksDict, ensuring reliability and security.

## 3.11 Server and API Layer (`server.py`)

### Functionality:

The `server.py` file provides a RESTful API for interacting with the blockchain. It handles requests for account management, node management, transaction processing, and blockchain synchronization. The server runs on Flask, providing endpoints for various blockchain operations.

### Interfaces:

**Account Management:**

`/account/new`: Creates a new account.

`/accounts`: Lists all accounts.

**Node Management:**

`/node/create`: Creates a new node.

`/nodes`: Lists all nodes.

**Transaction Management:**

`/transaction`: Creates a new transaction.

`/transaction/<hash>`: Retrieves a transaction by its hash.

`/mint`: Mints new tokens.

**Blockchain Management:**

`/mine`: Triggers manual mining of a new block.

`/blockchain`: Retrieves the entire blockchain.

`/block/<int:block_index>`: Retrieves a block by its index.

`/sync`: Synchronizes the blockchain with peers.

**Peer Management:**

`/peer/add`: Adds a new peer.

`/peer/remove`: Removes a peer.

### Interactions:

**Blockchain Core:** The server interfaces with the blockchain core to process requests and retrieve blockchain data.

**Account and Node Management:** Handles API requests related to account creation, node registration, and more.

**P2P Network:** The server coordinates blockchain synchronization and peer management through API endpoints.

### Security:

**Authentication:** Ensures that sensitive operations like minting tokens or registering nodes require proper authentication.

**Encryption:** Uses secure communication channels to protect API requests and responses.

### Structure:

**Flask Server:** Runs the REST API, providing an accessible interface for interacting with the blockchain.

## 3.12 Configuration Management (`config/settings.py`)
### Functionality:

The `settings.py` file handles configuration settings for the blockchain server, such as IP addresses, ports, network IDs, and various other parameters that can be dynamically adjusted during deployment or operation.

### Interfaces:

`update_config(...)`: Allows dynamic updating of configuration settings, such as IP address, port, network ID, and block time.

**Config Class:** Provides a centralized configuration model that other components reference for settings.

### Interactions:

**Server Initialization:** The `settings.py` file is referenced during server initialization to configure the network environment.

**Blockchain Core:** Provides parameters such as block time and gas fee multiplier, influencing blockchain operations.

**Networking:** Configures P2P networking parameters like maximum peers and timeouts.

### Security:

**Centralized Configuration:** Ensures that settings are consistently applied across blockchain components.

**Environment Variables:** Allows sensitive data, such as encryption keys, to be set using environment variables to avoid hardcoding.


### Structure:

**Config Class:** Encapsulates all configuration parameters, providing a single source of truth for the blockchain's environment.

## 3.13 Database Management (`blockchain/database.py)`
### Functionality:

The `database.py` file provides an abstraction layer for interacting with RocksDict (which uses RocksDB under the hood). It manages database operations for transactions, accounts, blocks, nodes, and contract states.

### Interfaces:

`save_transaction(hash, transaction_data)`: Saves a transaction in the database.

`get_transaction(hash)`: Retrieves a transaction using its hash.

`save_account(account_id, account_data)`: Stores account details in the database.

`get_account(account_id)`: Retrieves account details from the database.

`save_block(block_index, block_data)`: Saves a block in the database.

`get_block(block_index)`: Retrieves a block using its index.

`close()`: Closes the active database connection.

### Interactions:

**Blockchain Core:** Stores and retrieves data for blocks, transactions, and accounts.

**Account Management:** Stores and retrieves account-related data.

**Transaction Management:** Stores and retrieves transaction data and receipts.

### Security:

**RocksDict: **Ensures high-performance, key-value data management with integrity checks.

**Data Persistence:** Data is securely stored using RocksDict, ensuring it is retrievable even after restarts.

### Structure:

**RocksDict:** RocksDB-backed storage ensures scalability, high performance, and data integrity for the blockchain's core data.


# 4. API Reference
This section details the available API endpoints and commands for interacting with the Teserex Blockchain through the server. Each command includes a description, a sample curl request where applicable, and information on how to interact with the system.

## 4.1 Genesis Block Management
`genesis edit`

_Description:_ Edit the genesis block parameters (such as `network_id`, `block_time`, or `gas_fee_multiplier`).

_Endpoint:_ N/A (managed via configuration file).

_Example:_ Edit the genesis block through config updates.

`genesis view`

_Description:_ View the current genesis block.

_Endpoint:_ N/A (retrieve the block directly from data storage or through a query in the database).

_Example:_ View the genesis block in the `genesis_block.json` file.

## 4.2 Account Management
**`account new`**

_Description:_ Create a new account with a password, name, and organization ID.

Endpoint: `/account/new`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/account/new \
-H "Content-Type: application/json" \
-d '{
      "password": "toor",
      "name": "root",
      "org_id": "teserex"
    }'
```

**`account list`**

`Description: `List all accounts in the blockchain.
Endpoint: `/accounts`
```
Method: GET
Sample curl:

curl -X GET http://192.168.3.108:5001/accounts
```

**`account balance`**

_Description:_ View the balance of an account.

_Endpoint:_ N/A

_Example:_ Use the appropriate database query to retrieve account balance.

**`account delete`**

_Description:_ Remove an account from the blockchain.

_Endpoint:_ N/A

_Example:_ Implement removal through a secure request or administrative command.

## 4.3 Permission Management

**`permission add`**

_Description:_ Add a specific permission to an account.

_Endpoint:_ N/A

_Example:_ Modify permissions using the permission manager.

**`permission update`**

_Description:_ Refresh the permissions for all roles based on the system defaults or configuration file.

_Endpoint:_ `/permission/refresh`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/permission/refresh
```
## 4.4 Node Management
**`node new`**

_Description:_ Create a new node with a specified type, password, name, and role.

_Endpoint:_ `/node/create`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/node/create \
-H "Content-Type: application/json" \
-d '{
      "type": "validator",
      "password": "node_pass",
      "name": "Node1",
      "role": "admin",
	“Authenticating_Account”: “root”,
	“Authenticating_acc_pass”: “toor”
    }'
```

**`node register`**

_Description:_ Register an existing node on the network using its identifier and authentication details.

_Endpoint:_ N/A

_Example:_ Use the permission manager to register nodes securely.

**`node list`**

_Description:_ List all nodes currently registered on the blockchain network.

_Endpoint:_ /nodes
```
Method: GET
Sample curl:

curl -X GET http://192.168.3.108:5001/nodes
```
## 4.5 Token Management
**`mint`**

_Description:_ Mint new tokens to a specified account.

_Endpoint:_ `/mint`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/mint \
-H "Content-Type: application/json" \
-d '{
      "identifier": "root",
      "amount": 1000,
      "password": "toor"
    }'
```

**`send`**

_Description:_ Send tokens from one account to another, with an optional encrypted message.

_Endpoint:_ `/transaction`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/transaction \
-H "Content-Type: application/json" \
-d '{
      "sender": "root",
      "recipient": "account2",
      "amount": 500,
      "message": "Payment for services",
      "password": "toor",
      "encryption_key": "your-encryption-key"
    }'
```

## 4.6 Blockchain Management
**`blockchain`**

_Description:_ View the entire blockchain.

_Endpoint:_ `/blockchain`
```
Method: GET
Sample curl:

curl -X GET http://192.168.3.108:5001/blockchain
```

**`transaction <hash>`**

_Description:_ View the details of a specific transaction by its hash.

_Endpoint:_ `/transaction/<hash>`
```
Method: GET
Sample curl:

curl -X GET http://192.168.3.108:5001/transaction/<hash>
```
## 4.7 Encryption & Decryption
**`decode`**

_Description:_ Decode an encrypted message using the provided encryption key.

_Endpoint:_ N/A

_Example:_ Decrypt transaction messages using a secure method like Fernet encryption.

## 4.8 Smart Contract Management
**`contract register`**

_Description:_ Register a smart contract on the blockchain.

_Endpoint:_ N/A

_Example:_ Deploy contracts through the SmartContractManager.

**`contract execute`**

_Description:_ Execute a function of a smart contract.

_Endpoint:_ `/contract/execute`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/contract/execute \
-H "Content-Type: application/json" \
-d '{
      "contract_address": "contract1",
      "function_name": "executeAction",
      "args": ["arg1", "arg2"]
    }'
```

**`contract check`**

_Description:_ Check the status or details of a smart contract.

_Endpoint:_ N/A

_Example:_ Retrieve contract status by querying contract storage.

## 4.9 Peer Management
**`peer add`**

_Description:_ Add a new peer to the network.

_Endpoint:_ `/peer/add`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/peer/add \
-H "Content-Type: application/json" \
-d '{
      "address": "peer_address"
    }'
```

**`peer remove`**

_Description:_ Remove a peer from the network.

_Endpoint:_ `/peer/remove`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/peer/remove \
-H "Content-Type: application/json" \
-d '{
      "address": "peer_address"
    }'
```
## 4.10 Blockchain Synchronization
**`sync`**

_Description:_ Synchronize the blockchain with peers on the network.

_Endpoint:_ `/sync`
```
Method: POST
Sample curl:

curl -X POST http://192.168.3.108:5001/sync
```

