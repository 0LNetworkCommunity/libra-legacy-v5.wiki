1. Pull the branch v4.2.2
2. Build the project
3. make daemon
4. tail -f ~/logs/node.log | grep -e upgrade -e publish : you will see 'checking upgrade' once per epoch


In a new terminal:

To access cli: screen -rd cli

### Screen cli
make client 

In the client:

1. Derive the key pairs:
a r /root/libra/fixtures/mnemonic/carol.mnem
2. q b <#0 address>


In the node screen:

`git fetch && git checkout v4.2.3-rc.1 --force`

HEAD is now at d6a0eb9bc cli tool to create autopay instruction

Upgrade the libra node

`cargo build -p libra-node --release && sudo cp -f ~/libra/target/release/libra-node /usr/local/bin/libra-node`

`make daemon`


### Screen cli

Quit the client to ensure the latest version is loaded.

`make client`

Recover the keys
a r /root/libra/fixtures/mnemonic/carol.mnem


### Screen Node:
`cargo run --release -p stdlib -- --create-upgrade-payload`

Check if the latest file is created: `ls -l language/stdlib/staged/stdlib.mv`

vim ~/.0L/node.yaml
json_rpc:
  address: "127.0.0.1:8080"
  batch_size_limit: 20
  page_size_limit: 1000
  content_length_limit: 32768
>content_length_limit: 400000

`make daemon`

### Command Line 1: 
tail -f ~/logs/node.log | grep -e upgrade -e publish : you will see 'checking upgrade' once per epoch

### Screen cli

`oracle upgrade <0th address>  /root/libra/ language/stdlib/staged/stdlib.mv`

`waiting for 88E74DFED34420F2AD8032148280A84B with sequence number 54
.......................
transaction executed!
no events emitted
Successfully finished execution`

### Command Line 1: 
====================================== published 59 modules
====================================== end publish module at 1609978606365859

## Trouble Shooting:
1. Server returned error: reqwest::Error { kind: Status(413), url: "http://localhost:8080/" } --> Ensure you updated ~/.0L/node.yaml file
2. Transaction submission failed with error: JsonRpcError { code: -32001, message: "Server error: VM Validation error: INSUFFICIENT_BALANCE_FOR_TRANSACTION_FEE", data: Some(StatusCode(INSUFFICIENT_BALANCE_FOR_TRANSACTION_FEE)) }

