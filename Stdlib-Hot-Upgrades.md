## Summary
Hot upgrades to 0L stdlib require no halting of the network and are achieved through the Upgrade Oracle. This can be done when there are non-breaking changes to the vm (rust), and the stdlib (move) has migrations in place in case of schema changes.

The steps for a validator operator are:
1. (Rust) Build the new release of `libra-node`, while node is running.
2. Restart the node daemon.
3. (Move) Build the new stdlib.
4. From a CLI issue the `oracle upgrade` command to vote on upgrade.
5. Upgrade happens on the next epoch after 2/3 operators have reached consensus on upgrade.


### 0. Check HTTP content length limits in node.yaml
The node configurations may need to be updated from original configs:

`vim ~/.0L/node.yaml`

Look for this section:
```
json_rpc: address: "127.0.0.1:8080"
    batch_size_limit: 20
    page_size_limit: 1000
    content_length_limit: 32768
````
Change the last line to:

`content_length_limit: 400000`

**Note: that's 400,000, or 400kb**

### 1. Build new release of libra-node

Note: There's no need to stop daemon while building.

1. Pull the release `v4.2.3`

`git fetch && git checkout v4.2.3 -f`

2. build libra-node
```
cargo run -p stdlib --release
cargo build -p libra-node --release
cp -f ~/libra/target/release/libra-node /usr/local/bin/libra-node
```

### 2. Restart the node daemon.

`make daemon` will stop the node, and start again.
Note: if you are tailing logs, the tail will need to be restarted since the node.log file is wiped.

To observe the "upgrade tick" you can tail logs like this:

`tail -f ~/logs/node.log | grep -e upgrade -e publish`

you will see at block 2 of every epoch:
`====================================== checking upgrade`

### 3. (Move) Build the concatenated stdlib.mv binary.
The next step creates a file in `language/stdlib/staged/stdlib.mv`.

`cargo run --release -p stdlib -- --create-upgrade-payload`

Check if the latest file is created: `ls -l language/stdlib/staged/stdlib.mv`

### 4. From a CLI issue the `oracle upgrade` command to vote on upgrade.
Start a client
`make client`

You will be prompted for your mnemonic.

Check your accounts are recovered in client with: `account list`.

#### THE UPGRADE TRANSACTION
You will use your account address followed by the stdlib binary path.
`oracle upgrade <0th address in wallet> <absolute file path to stdlib>`

Which will look like:

`oracle upgrade 88E74DFED34420F2AD8032148280A84B /root/libra/language/stdlib/staged/stdlib.mv`  **NOTE THE ABSOLUTE PATH.**

or equivalent:

`o u 0 /root/libra/language/stdlib/staged/stdlib.mv`


If your tx is successful:
```
`waiting for 88E74DFED34420F2AD8032148280A84B with sequence number 54
.......................
transaction executed!
no events emitted
Successfully finished execution`
```

### 5. Upgrade tally

The upgrade happens on every "upgrade tick" (block 2 of the epoch) on the epoch following when 2/3 operators have reached consensus on upgrade.

in the node logs you will see:

```
====================================== checking upgrade
====================================== consensus reached
====================================== published 59 modules
====================================== end publish module at <timestamp>

```

## Trouble Shooting:	
1. Server returned error: reqwest::Error { kind: Status(413), url: "http://localhost:8080/" }

-- Ensure you updated ~/.0L/node.yaml file	

2. Transaction submission failed with error: JsonRpcError { code: -32001, message: "Server error: VM Validation error: INSUFFICIENT_BALANCE_FOR_TRANSACTION_FEE", data: Some(StatusCode(INSUFFICIENT_BALANCE_FOR_TRANSACTION_FEE)) }

-- This is likely testnet and you don't have balance from mining.
