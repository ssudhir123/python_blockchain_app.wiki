# Introduction and Overview of Blockchain (with Ethereum) 

   A blockchain is best described as a public database that is updated and shared across many computers in a network.

   "**Block**" refers to the fact that data and state is stored in sequential batches or "blocks". If you send ETH to someone else, the transaction data needs to be added to a block for it to be successful.

   "**Chain**" refers to the fact that each block cryptographically references its parent. A block's data cannot be changed without changing all subsequent blocks, which would require the consensus of the entire network.

   Each new block and the chain as a whole must be agreed upon by every node in the network. This is so everyone has the same data. For this to work, blockchains need a consensus mechanism.

   Ethereum currently uses a proof-of-work consensus mechanism. This means that anyone who wants to add new blocks to the chain must solve a difficult puzzle that you need a lot of computing power to work on.

## Nodes, Accounts, Transactions, Blocks, EVM and Gas

   **Nodes**: The real-life machines which are storing the EVM state. Nodes communicate with each other to propagate information about the EVM state and new state changes.

   **Ether**: The purpose of **Ether**, the cryptocurrency, is to allow for the existence of a market for computation. 

**Accounts**: Where ether is stored. Users can initialize accounts, deposit ether into the accounts, and transfer ether from their accounts to other users

**Gas**: Gas refers to the unit that measures the amount of computational effort required to execute specific operations on the Ethereum network. [Gas explained](https://youtu.be/AJvzNICwcwc)

**EVM**: The Ethereum Virtual Machine (EVM) is the runtime environment for smart contracts in Ethereum. All smart contracts and state changes on the Ethereum blockchain are executed by transactions.
 
**Smart Contracts** are the executable programs that run on the Ethereum blockchain.
 **Transaction** 
## End-2-End Transaction flow
Transaction:
An Ethereum transaction refers to an action initiated by an externally-owned account, in other words an account managed by a human, not a contract. For example, if Bob sends Alice 1 ETH, Bob's account must be debited and Alice's must be credited. This state-changing action takes place within a transaction.

Transactions, which change the state of the EVM, need to be broadcast to the whole network. Any node can broadcast a request for a transaction to be executed on the EVM; after this happens, a miner will execute the transaction and propagate the resulting state change to the rest of the network.

Transactions require a fee and must be mined to become valid. To make this overview simpler we'll cover gas fees and mining elsewhere.

A submitted transaction includes the following information:

* **recipient**– the receiving address (if an externally-owned account, the transaction will transfer value. If a contract account, the transaction will execute the contract code)
* **signature**– the identifier of the sender. This is generated when the sender's private key signs the transaction and confirms the sender has authorised this transaction
* **value**– amount of ETH to transfer from sender to recipient (in WEI, a denomination of ETH)
* **data**– optional field to include arbitrary data
* **gasLimit**– the maximum amount of gas units that can be consumed by the transaction. Units of gas represent computational steps
* **gasPrice**– the fee the sender pays per unit of gas

[LifeCycle of an Ethereum Transaction](https://medium.com/blockchannel/life-cycle-of-an-ethereum-transaction-e5c66bae0f6e)

![Transaction flow](https://github.com/ssudhir123/python_blockchain_app/blob/master/Screen%20Shot%202020-10-26%20at%2012.13.20%20AM.png)

## Write a Blockchain From Scratch
[Blockchain from Scratch](https://colab.research.google.com/drive/1__AneWLXyR613S9ZzyOHfWXEcom8Uv2b)
