To setup Mantis private network:

Add file with custom mantis configuration `private-genesis.json` :

```
{
  "extraData": "0x00",
  "nonce": "0x0000000000000042",
  "gasLimit": "0x2fefd8",
  "difficulty": "0x400",
  "ommersHash": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  "timestamp": "0x00",
  "coinbase": "0x0000000000000000000000000000000000000000",
  "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "alloc": {
    "d7a681378321f472adffb9fdded2712f677e0ba9": {"balance": 
    "1606938044258990275541962092341162602522202993782792835301376"}
  }
}
```
Update Mantis configuration ...

set `bootstrap-nodes` to `[]` (empty list)

set `coinbase` to some address

set `custom-genesis-file`  to point to `private-genesis.json` 

set `do-fast-sync = false`

set `blockchain.dao = null`

For your network to produce new blocks, you'll also need to enable miner: `mining.mining-enabled = true` (note it can take some time to generate DAG on first run).

If one of mantis clients in private network should perform fast-sync (e.g for testing purpose):

1. Option `sync.do-fast-sync` should be set to `true`  

1. Option `sync.target-block-offset` should be set to be less than the best block number currently existing in
private network. (e.g if current best block number = 500, then sync.target-block-offset < 500)
This ensures that target-block during fast-sync > 0
