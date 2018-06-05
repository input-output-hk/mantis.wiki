# Mallet

## Motivation

Mallet is a minimalist command line wallet for IELE (and KEVM) testnet. The goal is to provide a lightweight client the enables users to keep their private keys on their own machines (rather than on the Mantis nodes forming the testnet) and to issue transactions with parameters specific to IELE VM.

Mallet achieves this by storing encrypted private keys in a local directory and uses them to sign transactions to be sent as raw bytes to Mantis nodes via JSON RPC (`eth_sendRawTransaction`).

The goal of Mallet _is not_:
- to be user-friendly and idiot-proof - while using Mallet commands may be somewhat more convenient than using JSON RPC directly, the same level of knowledge is expected from users
- to provide transaction history or any blockchain explorer capabilities

## Technology

Mallet is highly dependent on Mantis code for the following functionality
- keystore - the same implementation is used as for `personal_*` API
- signing and RLP encoding of transactions
- creating JSON RPC requests

Therefore Mallet is just another application in the same Scala codebase, and it manifests as another run script in the distribution package: `bin/mallet`

Communication with Mantis nodes is done using `Akka HTTP` client API, and JSON requests and responses are built and parsed using `circe`.

Additionally, Mallet introduces a few dependencies for it's UI:
- `jline` - with `jna` for Windows support, provides the interactive shell
- `scala-parser-combinators` - for parsing the commands' syntax
- `scopt` - for command line options

## Installation/Running

Obtain and unzip Mantis [distribution package](https://github.com/input-output-hk/mantis/releases/download/iele_testnet_v0.1/mantis_iele-testnet_v0.1.zip). From the unarchived directory run:

```
bin/mallet https://kevm-testnet.iohkdev.io:8546/
```

where the above URL points to the deployment of the [KEVM Testnet](https://testnet.iohkdev.io/goguen/).

## Usage


### Interactive Shell

Upon running Mallet we enter an interactive shell from which various commands can be issued. Type `help` to get a list of available commands:

```
mallet> help
Available commands:
  getBalance
  getReceipt
  help
  importPrivateKey
  listAccounts
  newAccount
  selectAccount
  sendTransaction

Use 'help([command])' for more information
```

Or to display information about a particular command:
```
mallet> help(getBalance)
getBalance: get current funds of an account
usage:
  getBalance(address: Addr20*)
  (note: * - indicates optional parameter)

Provide [address] to get the balance of *any* account (the balance of a non-existent account will be zero)
or omit it to use currently selected account
```

### Setting up Accounts

A typical first use session may look like this. First import your private key to add your account to the list of accounts managed by Mallet:

```
mallet> importPrivateKey(0x21be78257f7c25b36f47809159bc00e340e6eb7c43b08e3dcc9f470aa0cc4455)
Enter password:
Repeat password:
0x28681158aa66d7b5643be454e38fc116635682ea
```

After providing the password the address of the account is displayed.

Note that the interactive shell keeps a history of commands which can be navigated with <kbd>&uarr;</kbd> and <kbd>&darr;</kbd> or <kbd>CTRL</kbd>+<kbd>R</kbd>. The `importPrivateKey` however, is not saved in history for security reasons.

Alternatively a new random private key can be generated using `newAccount` command:

```
mallet> newAccount
Enter password:
Repeat password:
0x1bec9343feaac447c46bce9db95d93128d56727d
```

Accounts managed by Mallet can be listed:
```
mallet> listAccounts
0x28681158aa66d7b5643be454e38fc116635682ea
0x1bec9343feaac447c46bce9db95d93128d56727d
```

### Sending Transactions

If a managed account has sufficient funds we can now issue a transaction. First we select the sender's account:
```
mallet> selectAccount(0x28681158aa66d7b5643be454e38fc116635682ea)

mallet> listAccounts
0x28681158aa66d7b5643be454e38fc116635682ea *
0x1bec9343feaac447c46bce9db95d93128d56727d
```

The selected account is indicated with an `*`. Now we can use the `sendTransaction` command:

```
mallet> sendTransaction(to = 0x1bec9343feaac447c46bce9db95d93128d56727d, gas = 100000, gasPrice = 1, value = 42000, data = "simple value transfer")
Enter password:
0xf3a4053c33522f3e98a1181b397a642ca87df9553cb0c84c41157b142bbbf40b
```

For each transaction to be sent the password for the selected account must be provided. The returned value is the transaction hash which can be used to obtain the transaction receipt. Note that this only means that the transaction has been received by the node, but not necessarily included in the blockchain yet - this may take up to 15 seconds and will be indicated by the availability of the receipt:

```
mallet> getReceipt(0xf3a4053c33522f3e98a1181b397a642ca87df9553cb0c84c41157b142bbbf40b)
{
    "transactionHash" : "0xf3a4053c33522f3e98a1181b397a642ca87df9553cb0c84c41157b142bbbf40b",
    "transactionIndex" : 0,
    "blockNumber" : 5573,
    "blockHash" : "0xfc6b8b836a147557bbdc2a5737b09178294aa0b20555a2393d6a6363a00ad995",
    "cumulativeGasUsed" : 22428,
    "gasUsed" : 22428,
    "contractAddress" : null,
    "logs" : [
    ]
}

mallet> getBalance(0x1bec9343feaac447c46bce9db95d93128d56727d)
42000
```

The `sendTransaction` command is used for KEVM testnet. It sends a standard ethereum transaction, where the distinction between _contract creation_ and _message call_ is made by providing (or not) the recipient's address - omit the `to` parameter for a contract creating transaction.

For IELE there are separate commands for _contract creation_ and _message call_: `iele_createContract` and `iele_messageCall`. Users should be aware which network they are connecting to and choose appropriate commands. Technically both IELE and KEVM transaction use the same JSON RPC method and the same transaction data structure (only the data field is encoded differently for these cases), thus choosing a wrong command will still send a transaction, but its execution may yield unexpected results.

### Command Arguments

Arguments to a command can be named or positional. For example, these two commands are equivalent:

```
sendTransaction(to = 0x1bec9343feaac447c46bce9db95d93128d56727d, gas = 100000, gasPrice = 1, value = 42000, data = "simple value transfer")
```

```
sendTransaction(0x1bec9343feaac447c46bce9db95d93128d56727d, 100000, 1, 42000, "simple value transfer")
```

It's a matter of convenience which style to choose.

Command arguments should follow simple typing rules:

| Type | Description | Examples|
|------|-------------|---------|
| `Addr20` | Valid Ethereum address; `0x`-prefixed sequence of hex bytes; between 1 and 20 bytes; if less than 20 - left-padded with zeroes |  `0x1bec9343feaac447c46bce9db95d93128d56727d`, `0x1` |
| `Hash32` | `0x`-prefixed sequence of hex bytes; exactly 32 bytes | ```0xf3a4053c33522f3e98a1181b397a642ca87df9553cb0c84c41157b142bbbf40b``` |
| `Number` | A decimal or hexadecimal integer | `123456789`, `-1`, `0xdeadbeef` |
| `CharSeq` | A quoted string | `"this is a short sentence"`, `""` |
| `Bytes` | Sequence of bytes of any length; numbers and string can also be interpreted as bytes | `0xcafebabe`, `0x` (empty sequence), `123`, `"hello world"` | 


### Non-interactive mode

Mallet can also be used in a non-interactive mode where commands are provided as command line options (useful for scripting), for example:

```
$ bin/mallet "http://localhost:8546" -a 0x28681158aa66d7b5643be454e38fc116635682ea -p 53cr3t -c "sendTransaction(to = 0x1bec9343feaac447c46bce9db95d93128d56727d, gas = 100000, gasPrice = 1, value = 42000)"
0x0a686bcd268cbcef4f6ce7c599cbbf403711435d0df20f9164dce159e2a2bf55
$ bin/mallet "http://localhost:8546" -c "getReceipt(0x0a686bcd268cbcef4f6ce7c599cbbf403711435d0df20f9164dce159e2a2bf55)"
{
    "transactionHash" : "0x0a686bcd268cbcef4f6ce7c599cbbf403711435d0df20f9164dce159e2a2bf55",
    "transactionIndex" : 0,
    "blockNumber" : 5582,
    "blockHash" : "0x188cc0cab27907c3d7ee4a5579b536302aae6e1db263cef3fb618a57e7a32731",
    "cumulativeGasUsed" : 21e3,
    "gasUsed" : 21e3,
    "contractAddress" : null,
    "logs" : [
    ]
}
```

When `-c` option is specified, Mallet runs the provided command and exits after printing the result. `-a` and `-p` switches specify account and password for sending a transaction. For commands like `getReceipt` these are not required.