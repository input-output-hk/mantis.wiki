# Deploying Smart Contract

1. First, we need a Solidity code of the Smart Contract we want to use, for example:
```
pragma solidity ^0.4.0;
contract Example {
   uint256 public num = 1;
    function setNum(uint256 _num) public {
        num = _num;
    }
}
```

refer to: [Solidity documentation](https://solidity.readthedocs.io/en/v0.4.24/) for more information on how to write Smart Contracts with Solidity.

2. Next, we ned to compile the Smart Contract to Ethereum bytecode. To do so, you can either:

    - use the [Remix IDE](https://remix.ethereum.org)
    - compile directly with Solidity:
        `solc --bin --abi example.sol`

3. We now need a testnet account that we'll use to deploy the Smart Contract.

    - Run the Testnet Wallet ([Instructions](https://testnet.iohkdev.io/goguen/testnet/get-started/testnet-wallet/))
    - Create a new account with `newAccount` command
    - use [Faucet](https://testnet.iohkdev.io/goguen/testnet/get-started/faucet-and-test-tokens/) to get some testnet tokens

3. Now, we can use the Testnet Wallet (Mallet) to deploy the compiled Smart Contract bytecode to testnet:

    - select your account with `selectAccount(<account address>)`
    - send the transaction:
        `sendTransaction(gas=10000000,gasPrice=5000000000,value=0,data=<contract data>)`
        where `<contract data>` is the compiled contract bytecode, for the example contract it's:
`6080604052600160005534801561001557600080fd5b5060dc806100246000396000f3006080604052600436106049576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff1680634e70b1dc14604e578063cd16ecbf146076575b600080fd5b348015605957600080fd5b50606060a0565b6040518082815260200191505060405180910390f35b348015608157600080fd5b50609e6004803603810190808035906020019092919050505060a6565b005b60005481565b80600081905550505600a165627a7a7230582002f148c572582ee97a16c73245651705c44c029d0e4ea99c2d63c4f3a078575d0029`
    remember to specify sufficient gas value (gas parameter) for your contract. You can check required gas using Remix IDE.

4. Check the contract address
    You can use transaction hash returned by Mallet to check it's status in [Testnet Block Explorer](https://testnet.iohkdev.io/goguen/explorer/). The "Contract Address" field will contain the address of newly created contract.

# Interacting with Smart Contract
TODO