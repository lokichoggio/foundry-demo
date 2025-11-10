## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ source .env

$ forge script script/Counter.s.sol:CounterScript --rpc-url $RPC_URL --private-key $PRIVATE_KEY

or 

$ forge create src/Counter.sol:Counter --rpc-url $RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast \
    --etherscan-api-key $ETHERSCAN_API_KEY \
    --verify
```

### Cast

test on sepolia

```shell
$ cast call 0xcae2e31b19ec7b197b57307d0a060d229b1cb5df "number()(uint256)" \
    --rpc-url $RPC_URL --private-key $PRIVATE_KEY

$ cast send 0xcae2e31b19ec7b197b57307d0a060d229b1cb5df "setNumber(uint256)" 100 \
    --rpc-url $RPC_URL --private-key $PRIVATE_KEY

$ cast send 0xcae2e31b19ec7b197b57307d0a060d229b1cb5df "increment()" \
    --rpc-url $RPC_URL --private-key $PRIVATE_KEY
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
