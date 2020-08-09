<a name="nimiqclient.nimiq_client"></a>
# nimiqclient.nimiq\_client

<a name="nimiqclient.nimiq_client.RawAccount"></a>
## RawAccount Objects

```python
class RawAccount()
```

Nimiq account returned by the server. The especific type is in the associated value.

<a name="nimiqclient.nimiq_client.LogLevel"></a>
## LogLevel Objects

```python
class LogLevel(str,  Enum)
```

Used to set the log level in the JSONRPC server.

<a name="nimiqclient.nimiq_client.LogLevel.TRACE"></a>
#### TRACE

Trace level log.

<a name="nimiqclient.nimiq_client.LogLevel.VERBOSE"></a>
#### VERBOSE

Verbose level log.

<a name="nimiqclient.nimiq_client.LogLevel.DEBUG"></a>
#### DEBUG

Debugging level log.

<a name="nimiqclient.nimiq_client.LogLevel.INFO"></a>
#### INFO

Info level log.

<a name="nimiqclient.nimiq_client.LogLevel.WARN"></a>
#### WARN

Warning level log.

<a name="nimiqclient.nimiq_client.LogLevel.ERROR"></a>
#### ERROR

Error level log.

<a name="nimiqclient.nimiq_client.LogLevel.ASSERT"></a>
#### ASSERT

Assertions level log.

<a name="nimiqclient.nimiq_client.InternalErrorException"></a>
## InternalErrorException Objects

```python
class InternalErrorException(Exception)
```

Internal error during a JSON RPC request.

<a name="nimiqclient.nimiq_client.RemoteErrorException"></a>
## RemoteErrorException Objects

```python
class RemoteErrorException(Exception)
```

Exception on the remote server.

<a name="nimiqclient.nimiq_client.NimiqClient"></a>
## NimiqClient Objects

```python
class NimiqClient()
```

API client for the Nimiq JSON RPC server.

**Arguments**:

- `scheme`: Protocol squeme, "http" or "https".
:type scheme: str, optional
- `user`: Authorized user.
:type user: str, optional
- `password`: Password for the authorized user.
:type password: str, optional
- `host`: Host IP address.
:type host: str, optional
- `port`: Host port.
:type port: int, optional
- `session`: Used to make all requests. If ommited requests.Session() is used.
:type session: Session, optional

<a name="nimiqclient.nimiq_client.NimiqClient.accounts"></a>
#### accounts

```python
 | accounts()
```

Returns a list of addresses owned by client.

**Returns**:

List of Accounts owned by the client.
:rtype: list of (Account or VestingContract or HTLC)

<a name="nimiqclient.nimiq_client.NimiqClient.blockNumber"></a>
#### blockNumber

```python
 | blockNumber()
```

Returns the height of most recent block.

**Returns**:

The current block height the client is on.
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.consensus"></a>
#### consensus

```python
 | consensus()
```

Returns information on the current consensus state.

**Returns**:

Consensus state. "established" is the value for a good state, other values indicate bad.
:rtype: ConsensusState

<a name="nimiqclient.nimiq_client.NimiqClient.constant"></a>
#### constant

```python
 | constant(constant, value=None)
```

Returns or overrides a constant value.
When no parameter is given, it returns the value of the constant. When giving a value as parameter,
it sets the constant to the given value. To reset the constant use resetConstant() instead.

**Arguments**:

- `constant`: The class and name of the constant (format should be "Class.CONSTANT").
:type constant: str
- `value`: The new value of the constant.
:type value: int, optional

**Returns**:

The value of the constant.
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.createAccount"></a>
#### createAccount

```python
 | createAccount()
```

Creates a new account and stores its private key in the client store.

**Returns**:

Information on the wallet that was created using the command.
:rtype: Wallet

<a name="nimiqclient.nimiq_client.NimiqClient.createRawTransaction"></a>
#### createRawTransaction

```python
 | createRawTransaction(transaction)
```

Creates and signs a transaction without sending it. The transaction can then be send via sendRawTransaction() without accidentally replaying it.

**Arguments**:

- `transaction`: The transaction object.
:type transaction: OutgoingTransaction

**Returns**:

Hex-encoded transaction.
:rtype: str

<a name="nimiqclient.nimiq_client.NimiqClient.getAccount"></a>
#### getAccount

```python
 | getAccount(address)
```

Returns details for the account of given address.

**Arguments**:

- `address`: Address to get account details.
:type address: str

**Returns**:

Details about the account. Returns the default empty basic account for non-existing accounts.
:rtype: Account or VestingContract or HTLC

<a name="nimiqclient.nimiq_client.NimiqClient.getBalance"></a>
#### getBalance

```python
 | getBalance(address)
```

Returns the balance of the account of given address.

**Arguments**:

- `address`: Address to check for balance.
:type address: str

**Returns**:

The current balance at the specified address (in smalest unit).
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.getBlockByHash"></a>
#### getBlockByHash

```python
 | getBlockByHash(hash, fullTransactions=None)
```

Returns information about a block by hash.

**Arguments**:

- `hash`: Hash of the block to gather information on.
:type hash: str
- `fullTransactions`: If True it returns the full transaction objects, if False only the hashes of the transactions.
:type fullTransactions: bool, optional

**Returns**:

A block object or None when no block was found.
:rtype: Block or None

<a name="nimiqclient.nimiq_client.NimiqClient.getBlockByNumber"></a>
#### getBlockByNumber

```python
 | getBlockByNumber(height, fullTransactions=None)
```

Returns information about a block by block number.

**Arguments**:

- `height`: The height of the block to gather information on.
:type height: int
- `fullTransactions`: If True it returns the full transaction objects, if False only the hashes of the transactions.
:type fullTransactions: bool, optional

**Returns**:

A block object or None when no block was found.
:rtype: Block or None

<a name="nimiqclient.nimiq_client.NimiqClient.getBlockTemplate"></a>
#### getBlockTemplate

```python
 | getBlockTemplate(address=None, extraData="")
```

Returns a template to build the next block for mining. This will consider pool instructions when connected to a pool.
If address and extraData are provided the values are overriden.

**Arguments**:

- `address`: The address to use as a miner for this block. This overrides the address provided during startup or from the pool.
:type address: str
- `extraData`: Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool.
:type extraData: str

**Returns**:

A block template object.
:rtype: BlockTemplate

<a name="nimiqclient.nimiq_client.NimiqClient.getBlockTransactionCountByHash"></a>
#### getBlockTransactionCountByHash

```python
 | getBlockTransactionCountByHash(hash)
```

Returns the number of transactions in a block from a block matching the given block hash.

**Arguments**:

- `hash`: Hash of the block.
:type hash: str

**Returns**:

Number of transactions in the block found, or None, when no block was found.
:rtype: int or None

<a name="nimiqclient.nimiq_client.NimiqClient.getBlockTransactionCountByNumber"></a>
#### getBlockTransactionCountByNumber

```python
 | getBlockTransactionCountByNumber(height)
```

Returns the number of transactions in a block matching the given block number.

**Arguments**:

- `height`: Height of the block.
:type height: int

**Returns**:

Number of transactions in the block found, or None, when no block was found.
:rtype: int or None

<a name="nimiqclient.nimiq_client.NimiqClient.getTransactionByBlockHashAndIndex"></a>
#### getTransactionByBlockHashAndIndex

```python
 | getTransactionByBlockHashAndIndex(hash, index)
```

Returns information about a transaction by block hash and transaction index position.

**Arguments**:

- `hash`: Hash of the block containing the transaction.
:type hash: str
- `index`: Index of the transaction in the block.
:type index: int

**Returns**:

A transaction object or None when no transaction was found.
:rtype: Transaction or None

<a name="nimiqclient.nimiq_client.NimiqClient.getTransactionByBlockNumberAndIndex"></a>
#### getTransactionByBlockNumberAndIndex

```python
 | getTransactionByBlockNumberAndIndex(height, index)
```

Returns information about a transaction by block number and transaction index position.

**Arguments**:

- `height`: Height of the block containing the transaction.
:type height: int
- `index`: Index of the transaction in the block.
:type index: int

**Returns**:

A transaction object or None when no transaction was found.
:rtype: Transaction or None

<a name="nimiqclient.nimiq_client.NimiqClient.getTransactionByHash"></a>
#### getTransactionByHash

```python
 | getTransactionByHash(hash)
```

Returns the information about a transaction requested by transaction hash.

**Arguments**:

- `hash`: Hash of a transaction.
:type hash: str

**Returns**:

A transaction object or None when no transaction was found.
:rtype: Transaction or None

<a name="nimiqclient.nimiq_client.NimiqClient.getTransactionReceipt"></a>
#### getTransactionReceipt

```python
 | getTransactionReceipt(hash)
```

Returns the receipt of a transaction by transaction hash.

**Arguments**:

- `hash`: Hash of a transaction.
:type hash: str

**Returns**:

A transaction receipt object, or None when no receipt was found.
:rtype: TransactionReceipt or None

<a name="nimiqclient.nimiq_client.NimiqClient.getTransactionsByAddress"></a>
#### getTransactionsByAddress

```python
 | getTransactionsByAddress(address, numberOfTransactions=None)
```

Returns the latest transactions successfully performed by or for an address.
Note that this information might change when blocks are rewinded on the local state due to forks.

**Arguments**:

- `address`: Address of which transactions should be gathered.
:type address: str
- `numberOfTransactions`: Number of transactions that shall be returned.
:type numberOfTransactions: int, optional

**Returns**:

List of transactions linked to the requested address.
:rtype: list of (Transaction)

<a name="nimiqclient.nimiq_client.NimiqClient.getWork"></a>
#### getWork

```python
 | getWork(address=None, extraData="")
```

Returns instructions to mine the next block. This will consider pool instructions when connected to a pool.

**Arguments**:

- `address`: The address to use as a miner for this block. This overrides the address provided during startup or from the pool.
:type address: str
- `extraData`: Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool.
:type extraData: str

**Returns**:

Mining work instructions.
:rtype: WorkInstructions

<a name="nimiqclient.nimiq_client.NimiqClient.hashrate"></a>
#### hashrate

```python
 | hashrate()
```

Returns the number of hashes per second that the node is mining with.

**Returns**:

Number of hashes per second.
:rtype: float

<a name="nimiqclient.nimiq_client.NimiqClient.log"></a>
#### log

```python
 | log(tag, level)
```

Sets the log level of the node.

**Arguments**:

- `tag`: Tag: If "*" the log level is set globally, otherwise the log level is applied only on this tag.
:type tag: str
- `level`: Minimum log level to display.
:type level: LogLevel

**Returns**:

True if the log level was changed, False otherwise.
:rtype: bool

<a name="nimiqclient.nimiq_client.NimiqClient.mempool"></a>
#### mempool

```python
 | mempool()
```

Returns information on the current mempool situation. This will provide an overview of the number of transactions sorted into buckets based on their fee per byte (in smallest unit).

**Returns**:

Mempool information.
:rtype: MempoolInfo

<a name="nimiqclient.nimiq_client.NimiqClient.mempoolContent"></a>
#### mempoolContent

```python
 | mempoolContent(fullTransactions=None)
```

Returns transactions that are currently in the mempool.

**Arguments**:

- `fullTransactions`: If True includes full transactions, if False includes only transaction hashes.
:type fullTransactions: bool, optional

**Returns**:

List of transactions (either represented by the transaction hash or a transaction object).
:rtype: list of (Transaction or str)

<a name="nimiqclient.nimiq_client.NimiqClient.minerAddress"></a>
#### minerAddress

```python
 | minerAddress()
```

Returns the miner address.

**Returns**:

The miner address configured on the node.
:rtype: str

<a name="nimiqclient.nimiq_client.NimiqClient.minerThreads"></a>
#### minerThreads

```python
 | minerThreads(threads=None)
```

Returns or sets the number of CPU threads for the miner.
When no parameter is given, it returns the current number of miner threads.
When a value is given as parameter, it sets the number of miner threads to that value.

**Arguments**:

- `threads`: The number of threads to allocate for mining.
:type threads: int, optional

**Returns**:

The number of threads allocated for mining.
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.minFeePerByte"></a>
#### minFeePerByte

```python
 | minFeePerByte(fee=None)
```

Returns or sets the minimum fee per byte.
When no parameter is given, it returns the current minimum fee per byte.
When a value is given as parameter, it sets the minimum fee per byte to that value.

**Arguments**:

- `fee`: The new minimum fee per byte.
:type fee: int, optional

**Returns**:

The new minimum fee per byte.
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.mining"></a>
#### mining

```python
 | mining(state=None)
```

Returns true if client is actively mining new blocks.
When no parameter is given, it returns the current state.
When a value is given as parameter, it sets the current state to that value.

**Arguments**:

- `state`: The state to be set.
:type state: bool

**Returns**:

True if the client is mining, otherwise False.
:rtype: bool

<a name="nimiqclient.nimiq_client.NimiqClient.peerCount"></a>
#### peerCount

```python
 | peerCount()
```

Returns number of peers currently connected to the client.

**Returns**:

Number of connected peers.
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.peerList"></a>
#### peerList

```python
 | peerList()
```

Returns list of peers known to the client.

**Returns**:

The list of peers.
:rtype: list of (Peer)

<a name="nimiqclient.nimiq_client.NimiqClient.peerState"></a>
#### peerState

```python
 | peerState(address, command=None)
```

Returns the state of the peer.
When no command is given, it returns peer state.
When a value is given for command, it sets the peer state to that value.

**Arguments**:

- `address`: The address of the peer.
:type address: str
- `command`: The command to send.
:type command: PeerStateCommand

**Returns**:

The current state of the peer.
:rtype: Peer

<a name="nimiqclient.nimiq_client.NimiqClient.pool"></a>
#### pool

```python
 | pool(address=None)
```

Returns or sets the mining pool.
When no parameter is given, it returns the current mining pool.
When a value is given as parameter, it sets the mining pool to that value.

**Arguments**:

- `address`: The mining pool connection string ("url:port") or boolean to enable/disable pool mining.
:type address: str, optional

**Returns**:

The mining pool connection string, or None if not enabled.
:rtype: str or None

<a name="nimiqclient.nimiq_client.NimiqClient.poolConfirmedBalance"></a>
#### poolConfirmedBalance

```python
 | poolConfirmedBalance()
```

Returns the confirmed mining pool balance.

**Returns**:

The confirmed mining pool balance (in smallest unit).
:rtype: int

<a name="nimiqclient.nimiq_client.NimiqClient.poolConnectionState"></a>
#### poolConnectionState

```python
 | poolConnectionState()
```

Returns the connection state to mining pool.

**Returns**:

The mining pool connection state.
:rtype: PoolConnectionState

<a name="nimiqclient.nimiq_client.NimiqClient.sendRawTransaction"></a>
#### sendRawTransaction

```python
 | sendRawTransaction(transaction)
```

Sends a signed message call transaction or a contract creation, if the data field contains code.

**Arguments**:

- `transaction`: The hex encoded signed transaction
:type transaction: str

**Returns**:

The Hex-encoded transaction hash.
:rtype: str

<a name="nimiqclient.nimiq_client.NimiqClient.sendTransaction"></a>
#### sendTransaction

```python
 | sendTransaction(transaction)
```

Creates new message call transaction or a contract creation, if the data field contains code.

**Arguments**:

- `transaction`: The transaction object.
:type transaction: OutgoingTransaction

**Returns**:

The Hex-encoded transaction hash.
:rtype: str

<a name="nimiqclient.nimiq_client.NimiqClient.submitBlock"></a>
#### submitBlock

```python
 | submitBlock(block)
```

Submits a block to the node. When the block is valid, the node will forward it to other nodes in the network.

**Arguments**:

- `block`: Hex-encoded full block (including header, interlink and body). When submitting work from getWork, remember to include the suffix.
:type block: Block

<a name="nimiqclient.nimiq_client.NimiqClient.syncing"></a>
#### syncing

```python
 | syncing()
```

Returns an object with data about the sync status or False.

**Returns**:

An object with sync status data or False, when not syncing.
:rtype: SyncStatus

<a name="nimiqclient.nimiq_client.NimiqClient.getRawTransactionInfo"></a>
#### getRawTransactionInfo

```python
 | getRawTransactionInfo(transaction)
```

Deserializes hex-encoded transaction and returns a transaction object.

**Arguments**:

- `transaction`: The hex encoded signed transaction.
:type transaction: str

**Returns**:

The transaction object.
:rtype: Transaction

<a name="nimiqclient.nimiq_client.NimiqClient.resetConstant"></a>
#### resetConstant

```python
 | resetConstant(constant)
```

Resets the constant to default value.

**Arguments**:

- `constant`: Name of the constant.
:type constant: str

**Returns**:

The new value of the constant.
:rtype: int

<a name="nimiqclient.models"></a>
# nimiqclient.models

<a name="nimiqclient.models.miner"></a>
# nimiqclient.models.miner

<a name="nimiqclient.models.miner.PoolConnectionState"></a>
## PoolConnectionState Objects

```python
class PoolConnectionState(int,  Enum)
```

Pool connection state information returned by the server.

<a name="nimiqclient.models.miner.PoolConnectionState.CONNECTED"></a>
#### CONNECTED

Connected.

<a name="nimiqclient.models.miner.PoolConnectionState.CONNECTING"></a>
#### CONNECTING

Connecting.

<a name="nimiqclient.models.miner.PoolConnectionState.CLOSED"></a>
#### CLOSED

Closed.

<a name="nimiqclient.models.miner.WorkInstructions"></a>
## WorkInstructions Objects

```python
class WorkInstructions()
```

Work instructions receipt returned by the server.

**Arguments**:

- `data`: Hex-encoded block header. This is what should be passed through the hash function.
The last 4 bytes describe the nonce, the 4 bytes before are the current timestamp.
Most implementations allow the miner to arbitrarily choose the nonce and to update the timestamp without requesting new work instructions.
:type data: str
- `suffix`: Hex-encoded block without the header. When passing a mining result to submitBlock, append the suffix to the data string with selected nonce.
:type suffix: str
- `target`: Compact form of the hash target to submit a block to this client.
:type target: int
- `algorithm`: Field to describe the algorithm used to mine the block. Always nimiq-argon2 for now.
:type algorithm: str

<a name="nimiqclient.models.transaction"></a>
# nimiqclient.models.transaction

<a name="nimiqclient.models.transaction.OutgoingTransaction"></a>
## OutgoingTransaction Objects

```python
class OutgoingTransaction()
```

Used to pass the data to send transaccions.

**Arguments**:

- `from_`: The address the transaction is send from.
:type from_: str
- `fromType`: The account type at the given address.
:type fromType: AccountType, optional
- `to`: The address the transaction is directed to.
:type to: str
- `toType`: The account type at the given address.
:type toType: AccountType, optional
- `value`: Integer of the value (in smallest unit) sent with this transaction.
:type value: int
- `fee`: Integer of the fee (in smallest unit) for this transaction.
:type fee: int
- `data`: Hex-encoded contract parameters or a message.
:type data: str, optional

<a name="nimiqclient.models.transaction.Transaction"></a>
## Transaction Objects

```python
class Transaction()
```

Transaction returned by the server.

**Arguments**:

- `hash`: Hex-encoded hash of the transaction.
:type hash: str
- `blockHash`: Hex-encoded hash of the block containing the transaction.
:type blockHash: str, optional
- `blockNumber`: Height of the block containing the transaction.
:type blockNumber: int, optional
- `timestamp`: UNIX timestamp of the block containing the transaction.
:type timestamp: int, optional
- `confirmations`: Number of confirmations of the block containing the transaction.
:type confirmations: int, optional
- `transactionIndex`: Index of the transaction in the block.
:type transactionIndex: int, optional
- `from_`: Hex-encoded address of the sending account.
:type from_: str
- `fromAddress`: Nimiq user friendly address (NQ-address) of the sending account.
:type fromAddress: str
- `to`: Hex-encoded address of the recipient account.
:type to: str
- `toAddress`: Nimiq user friendly address (NQ-address) of the recipient account.
:type toAddress: str
- `value`: Integer of the value (in smallest unit) sent with this transaction.
:type value: int
- `fee`: Integer of the fee (in smallest unit) for this transaction.
:type fee: int
- `data`: Hex-encoded contract parameters or a message.
:type data: str, optional
- `flags`: Bit-encoded transaction flags.
:type flags: int
- `valid`: Is valid transaction.
:type valid: bool, optional
- `inMempool`: Transaction is in mempool.
:type inMempool: bool, optional

<a name="nimiqclient.models.transaction.Transaction.fromDict"></a>
#### fromDict

```python
 | @staticmethod
 | fromDict(transaction)
```

Create Transaction object from dict

**Arguments**:

- `transaction`: dict with transaction data.
:type: dict

**Returns**:

Transaction object.
:rtype: Transaction

<a name="nimiqclient.models.transaction.TransactionReceipt"></a>
## TransactionReceipt Objects

```python
class TransactionReceipt()
```

Transaction receipt returned by the server.

**Arguments**:

- `transactionHash`: Hex-encoded hash of the transaction.
:type transactionHash: str
- `transactionIndex`: Integer of the transactions index position in the block.
:type transactionIndex: int
- `blockHash`: Hex-encoded hash of the block where this transaction was in.
:type blockHash: str
- `blockNumber`: Block number where this transaction was in.
:type blockNumber: int
- `confirmations`: Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).
:type confirmations: int
- `timestamp`: Timestamp of the block where this transaction was in.
:type timestamp: int

<a name="nimiqclient.models.peer"></a>
# nimiqclient.models.peer

<a name="nimiqclient.models.peer.PeerAddressState"></a>
## PeerAddressState Objects

```python
class PeerAddressState(int,  Enum)
```

Peer address state returned by the server.

<a name="nimiqclient.models.peer.PeerAddressState.NEW"></a>
#### NEW

New peer.

<a name="nimiqclient.models.peer.PeerAddressState.ESTABLISHED"></a>
#### ESTABLISHED

Established peer.

<a name="nimiqclient.models.peer.PeerAddressState.TRIED"></a>
#### TRIED

Already tried peer.

<a name="nimiqclient.models.peer.PeerAddressState.FAILED"></a>
#### FAILED

Peer failed.

<a name="nimiqclient.models.peer.PeerAddressState.BANNED"></a>
#### BANNED

Balled peer.

<a name="nimiqclient.models.peer.PeerConnectionState"></a>
## PeerConnectionState Objects

```python
class PeerConnectionState(int,  Enum)
```

Peer connection state returned by the server.

<a name="nimiqclient.models.peer.PeerConnectionState.NEW"></a>
#### NEW

New connection.

<a name="nimiqclient.models.peer.PeerConnectionState.CONNECTING"></a>
#### CONNECTING

Connecting.

<a name="nimiqclient.models.peer.PeerConnectionState.CONNECTED"></a>
#### CONNECTED

Connected.

<a name="nimiqclient.models.peer.PeerConnectionState.NEGOTIATING"></a>
#### NEGOTIATING

Negotiating connection.

<a name="nimiqclient.models.peer.PeerConnectionState.ESTABLISHED"></a>
#### ESTABLISHED

Connection established.

<a name="nimiqclient.models.peer.PeerConnectionState.CLOSED"></a>
#### CLOSED

Connection closed.

<a name="nimiqclient.models.peer.PeerStateCommand"></a>
## PeerStateCommand Objects

```python
class PeerStateCommand(str,  Enum)
```

Commands to change the state of a peer.

<a name="nimiqclient.models.peer.PeerStateCommand.CONNECT"></a>
#### CONNECT

Connect.

<a name="nimiqclient.models.peer.PeerStateCommand.DISCONNECT"></a>
#### DISCONNECT

Disconnect.

<a name="nimiqclient.models.peer.PeerStateCommand.BAN"></a>
#### BAN

Ban.

<a name="nimiqclient.models.peer.PeerStateCommand.UNBAN"></a>
#### UNBAN

Unban.

<a name="nimiqclient.models.peer.Peer"></a>
## Peer Objects

```python
class Peer()
```

Peer information returned by the server.

**Arguments**:

- `id`: Peer id.
:type id: str
- `address`: Peer address.
:type address: str
- `addressState`: Peer address state.
:type addressState: int
- `connectionState`: Peer connection state.
:type connectionState: PeerConnectionState, optional
- `version`: Node version the peer is running.
:type version: int, optional
- `timeOffset`: Time offset with the peer (in miliseconds).
:type timeOffset: int, optional
- `headHash`: Hash of the head block of the peer.
:type headHash: str, optional
- `latency`: Latency to the peer.
:type latency: int, optional
- `rx`: Received bytes.
:type rx: int, optional
- `tx`: Sent bytes.
:type tx: int, optional

<a name="nimiqclient.models.mempool"></a>
# nimiqclient.models.mempool

<a name="nimiqclient.models.mempool.MempoolInfo"></a>
## MempoolInfo Objects

```python
class MempoolInfo()
```

Mempool information returned by the server.

<a name="nimiqclient.models.node"></a>
# nimiqclient.models.node

<a name="nimiqclient.models.node.ConsensusState"></a>
## ConsensusState Objects

```python
class ConsensusState(str,  Enum)
```

Consensus state returned by the server.

<a name="nimiqclient.models.node.ConsensusState.CONNECTING"></a>
#### CONNECTING

Connecting.

<a name="nimiqclient.models.node.ConsensusState.SYNCING"></a>
#### SYNCING

Syncing blocks.

<a name="nimiqclient.models.node.ConsensusState.ESTABLISHED"></a>
#### ESTABLISHED

Consensus established.

<a name="nimiqclient.models.node.SyncStatus"></a>
## SyncStatus Objects

```python
class SyncStatus()
```

Syncing status returned by the server.

**Arguments**:

- `startingBlock`: The block at which the import started (will only be reset, after the sync reached his head).
:type startingBlock: int
- `currentBlock`: The current block, same as blockNumber.
:type currentBlock: int
- `highestBlock`: The estimated highest block.
:type highestBlock: int

<a name="nimiqclient.models.block"></a>
# nimiqclient.models.block

<a name="nimiqclient.models.block.Block"></a>
## Block Objects

```python
class Block()
```

Block returned by the server.

**Arguments**:

- `number`: Height of the block.
:type number: int
- `hash`: Hex-encoded 32-byte hash of the block.
:type hash: str
- `pow`: Hex-encoded 32-byte Proof-of-Work hash of the block.
:type pow: str
- `parentHash`: Hex-encoded 32-byte hash of the predecessor block.
:type parentHash: str
- `nonce`: The nonce of the block used to fulfill the Proof-of-Work.
:type nonce: int
- `bodyHash`: Hex-encoded 32-byte hash of the block body Merkle root.
:type bodyHash: str
- `accountsHash`: Hex-encoded 32-byte hash of the accounts tree root.
:type accountsHash: str
- `difficulty`: Block difficulty, encoded as decimal number in string.
:type difficulty: str
- `timestamp`: UNIX timestamp of the block.
:type timestamp: int
- `confirmations`: Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).
:type confirmations: int
- `miner`: Hex-encoded 20 byte address of the miner of the block.
:type miner: str
- `minerAddress`: User friendly address (NQ-address) of the miner of the block.
:type minerAddress: str
- `extraData`: Hex-encoded value of the extra data field, maximum of 255 bytes.
:type extraData: str
- `size`: Block size in byte.
:type size: int
- `transactions`: List of transactions. Either represented by the transaction hash or a Transaction object.
:type transactions: list of (Transaction or str)

<a name="nimiqclient.models.block.BlockTemplateHeader"></a>
## BlockTemplateHeader Objects

```python
class BlockTemplateHeader()
```

Block template header returned by the server.

**Arguments**:

- `version`: Version in block header.
:type version: int
- `prevHash`: 32-byte hex-encoded hash of the previous block.
:type prevHash: str
- `interlinkHash`: 32-byte hex-encoded hash of the interlink.
:type interlinkHash: str
- `accountsHash`: 32-byte hex-encoded hash of the accounts tree.
:type accountsHash: str
- `nBits`: Compact form of the hash target for this block.
:type nBits: int
- `height`: Height of the block in the block chain (also known as block number).
:type height: int

<a name="nimiqclient.models.block.BlockTemplateBody"></a>
## BlockTemplateBody Objects

```python
class BlockTemplateBody()
```

Block template body returned by the server.

**Arguments**:

- `hash`: 32-byte hex-encoded hash of the block body.
:type hash: str
- `minerAddr`: 20-byte hex-encoded miner address.
:type minerAddr: str
- `extraData`: Hex-encoded value of the extra data field.
:type extraData: str
- `transactions`: List of hex-encoded transactions for this block.
:type transactions: str
- `prunedAccounts`: List of hex-encoded pruned accounts for this block.
:type prunedAccounts: str
- `merkleHashes`: List of hex-encoded hashes that verify the path of the miner address in the merkle tree. This can be used to change the miner address easily.
:type merkleHashes: str

<a name="nimiqclient.models.block.BlockTemplate"></a>
## BlockTemplate Objects

```python
class BlockTemplate()
```

Block template returned by the server.

**Arguments**:

- `header`: Block template header returned by the server.
:type header: BlockTemplateHeader
- `interlink`: Hex-encoded interlink.
:type interlink: str
- `body`: Block template body returned by the server.
:type body: BlockTemplateBody
- `target`: Compact form of the hash target to submit a block to this client.
:type target: int

<a name="nimiqclient.models.account"></a>
# nimiqclient.models.account

<a name="nimiqclient.models.account.AccountType"></a>
## AccountType Objects

```python
class AccountType(int,  Enum)
```

Type of a Nimiq account.

<a name="nimiqclient.models.account.AccountType.BASIC"></a>
#### BASIC

Normal Nimiq account.

<a name="nimiqclient.models.account.AccountType.VESTING"></a>
#### VESTING

Vesting contract.

<a name="nimiqclient.models.account.AccountType.HTLC"></a>
#### HTLC

Hashed Timelock Contract.

<a name="nimiqclient.models.account.Account"></a>
## Account Objects

```python
class Account()
```

Normal Nimiq account object returned by the server.

**Arguments**:

- `id`: Hex-encoded 20 byte address.
:type id: str
- `address`: User friendly address (NQ-address).
:type address: str
- `balance`: Balance of the account (in smallest unit).
:type balance: int
- `type`: The account type associated with the account.
:type type: AccountType

<a name="nimiqclient.models.account.VestingContract"></a>
## VestingContract Objects

```python
class VestingContract(Account)
```

Vesting contract object returned by the server.

**Arguments**:

- `id`: Hex-encoded 20 byte address.
:type id: str
- `address`: User friendly address (NQ-address).
:type address: str
- `balance`: Balance of the account (in smallest unit).
:type balance: int
- `type`: The account type associated with the account.
:type type: AccountType
- `owner`: Hex-encoded 20 byte address of the owner of the vesting contract.
:type owner: str
- `ownerAddress`: User friendly address (NQ-address) of the owner of the vesting contract.
:type ownerAddress: str
- `vestingStart`: The block that the vesting contracted commenced.
:type vestingStart: int
- `vestingStepBlocks`: The number of blocks after which some part of the vested funds is released.
:type vestingStepBlocks: int
- `vestingStepAmount`: The amount (in smallest unit) released every vestingStepBlocks blocks.
:type vestingStepAmount: int
- `vestingTotalAmount`: The total amount (in smallest unit) that was provided at the contract creation.
:type vestingTotalAmount: int

<a name="nimiqclient.models.account.HTLC"></a>
## HTLC Objects

```python
class HTLC(Account)
```

Hashed Timelock Contract object returned by the server.

**Arguments**:

- `id`: Hex-encoded 20 byte address.
:type id: str
- `address`: User friendly address (NQ-address).
:type address: str
- `balance`: Balance of the account (in smallest unit).
:type balance: int
- `type`: The account type associated with the account.
:type type: AccountType
- `sender`: Hex-encoded 20 byte address of the sender of the HTLC.
:type sender: str
- `senderAddress`: User friendly address (NQ-address) of the sender of the HTLC.
:type senderAddress: str
- `recipient`: Hex-encoded 20 byte address of the recipient of the HTLC.
:type recipient: str
- `recipientAddress`: User friendly address (NQ-address) of the recipient of the HTLC.
:type recipientAddress: str
- `hashRoot`: Hex-encoded 32 byte hash root.
:type hashRoot: str
- `hashAlgorithm`: Hash algorithm.
:type hashAlgorithm: int
- `hashCount`: Number of hashes this HTLC is split into.
:type hashCount: int
- `timeout`: Block after which the contract can only be used by the original sender to recover funds.
:type timeout: int
- `totalAmount`: The total amount (in smallest unit) that was provided at the contract creation.
:type totalAmount: int

<a name="nimiqclient.models.account.Wallet"></a>
## Wallet Objects

```python
class Wallet()
```

Nimiq wallet returned by the server.

**Arguments**:

- `id`: Hex-encoded 20 byte address.
:type id: str
- `address`: User friendly address (NQ-address).
:type address: str
- `publicKey`: Hex-encoded 32 byte Ed25519 public key.
:type publicKey: str
- `privateKey`: Hex-encoded 32 byte Ed25519 private key.
:type privateKey: str, optional

