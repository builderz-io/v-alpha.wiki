# How to install a local test version

## Prerequisites

- **[NodeJS/npm](https://nodejs.org/)** to start the local servers for the Entity Store and Interface
- **[MongoDB](https://docs.mongodb.com/manual/installation/)** to run the Entity Store
- **[Truffle](https://www.trufflesuite.com/truffle)** if you want to use a local Ethereum test chain for transactions
- **[Metamask browser extention](https://metamask.io/)** if you want to use Truffle with a wallet


## Known issues

*as of December 2020* - When using Truffle with MetaMask, MetaMask has to be reset every time Truffle is restarted, otherwise transactions will fail. This is possibly due to nonce difference. You can reset MetaMask under Settings > Extended Settings > Reset Account.

## Setup

Please see the INSTALL file in the main repository.