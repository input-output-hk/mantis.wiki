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
In this guide we will use the web3 Javascript library to interact with our Smart Contract.
- First, install the lib: `npm install -g web3`
- Then, run the console: `node`.

Next we need to create a web3 object that will connect to the testnet:
```
const Web3 = require('web3');
const web3 = new Web3("https://kevm-testnet.iohkdev.io:8546/");
```

Now we need our contract's ABI. If you used `solc` to compile your contract, it will be the second part of the output, the json array.
You can find it in Remix IDE as well ("Details" button).
The ABI of example contract from previous section is: `[{"constant":true,"inputs":[],"name":"num","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_num","type":"uint256"}],"name":"setNum","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"}]`.

Once we have the ABI and the contract address (from previous section) we can create a web3 contract object for it:
```
const contract = new web3.eth.Contract(<abi_json_array>, "<contract_address>") 
```

Now we can get the value of "num" field with a call:
```
> contract.methods.num().call(function(err, res) { console.log(res); })
Promise{ <pending> }
> 1
```
we can see that value "1" has been returned.


If we want to modify the value of num, we need to send a transaction using Mallet. For this we need to encode the function call first:
```
> contract.methods.setNum(123).encodeABI()
'0xcd16ecbf000000000000000000000000000000000000000000000000000000000000007b'
```

the return value is what we should put in the data field of transaction:

```
sendTransaction(gas=10000000,gasPrice=5000000000,value=0,data=0xcd16ecbf000000000000000000000000000000000000000000000000000000000000007b,to=<contract_address>)
```

if we now read the "num" value again, we should see the updated value:
```
> contract.methods.num().call(function(err, res) { console.log(res); }) 
Promise { <pending> } 
> 123
```

note, it may take a while for your transactions to be included in the blockchain (and update the value).
The best way to check if it has already been mined is using `getReceipt(<tx_hash>)` command in Mallet (tx_hash is the return value you get from sending a transaction).

