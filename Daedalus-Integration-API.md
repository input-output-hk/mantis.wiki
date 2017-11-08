# This page documents the new API calls added for Daedalus integration

## `daedalus_changePassphrase`

Changes the passphrase used to unlock an account/wallet

#### parameters
`params: [address, old_passphrase, new_passphrase]`

#### returns
nothing - empty string on success

#### example usage:

_1._

request:

`curl --data '{"jsonrpc":"2.0","method":"daedalus_changePassphrase","params":["aa6826f00d01fe4085f0c3dd12778e206ce4e2ac","oldpassword","new5tr0ng3rPassw0rd"],"id":67}' -H "Content-Type: application/json" -X POST localhost:8546`

response:

`{"jsonrpc": "2.0", "result": "", "id": 67}`

_2._

request: 

`curl --data '{"jsonrpc":"2.0","method":"daedalus_changePassphrase","params":["aa6826f00d01fe4085f0c3dd12778e206ce4e2ac","badpassword","new5tr0ng3rPassw0rd"],"id":67}' -H "Content-Type: application/json" -X POST localhost:8546`

response: 

`{"jsonrpc": "2.0", "error": {"code": -32000, "message": "Could not decrypt key with given passphrase"}, "id": 67 }`


## `daedalus_deleteWallet`

Method deletes existing wallet from disk

#### parameters
 1. `Address`, address/public_key of account 

  `params:["55640f3362778e36016eeed13e6dcaaf0f7508dd"]`

#### returns
 1. `Boolean`, an indication that account was deleted

#### possible errors
`JsonRpcError { code: -32000, msg: "No key found for the given address" }` - in case given address was not found


`JsonRpcError { code: -32000, msg: message }` - in case there as some IO error during deletion

#### example usage 
_1._
request:
 
`curl --data '{"method":"daedalus_deleteWallet","params":["55640f3362778e36016eeed13e6dcaaf0f7508dd"],"id":1,"jsonrpc":"2.0"}' -H "Content-Type: application/json" -X POST localhost:8546` 

returns:

`{"jsonrpc":"2.0","result":true,"id":1}`

_2._
request:

`curl --data '{"method":"daedalus_deleteWallet","params":["55640f3362778e36016eeed13e6dcaaf0f7508dd"],"id":1,"jsonrpc":"2.0"}' -H "Content-Type: application/json" -X POST localhost:8546`

returns:

`{"jsonrpc":"2.0","error":{"code":-32000,"message":"No key found for the given address"},"id":1}`

## `daedalus_getAccountTransactions`

Returns account transactions (both sent and received) from a range of blocks. The response also includes pending transactions.

#### parameters
`params: [address, from_block_num, to_block_num]`

#### returns
an object containing two lists of transactions:
{"sent": [tx], "received": [tx]}
