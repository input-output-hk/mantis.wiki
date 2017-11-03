# This page documents the new API calls added for Daedalus integration

## `personal_deleteWallet`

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
 
`curl --data '{"method":"personal_deleteWallet","params":["55640f3362778e36016eeed13e6dcaaf0f7508dd"],"id":1,"jsonrpc":"2.0"}' -H "Content-Type: application/json" -X POST localhost:8546` 

returns:

`{"jsonrpc":"2.0","result":true,"id":1}`

_2._
request:

`curl --data '{"method":"personal_deleteWallet","params":["55640f3362778e36016eeed13e6dcaaf0f7508dd"],"id":1,"jsonrpc":"2.0"}' -H "Content-Type: application/json" -X POST localhost:8546`

returns:

`{"jsonrpc":"2.0","error":{"code":-32000,"message":"No key found for the given address"},"id":1}`




