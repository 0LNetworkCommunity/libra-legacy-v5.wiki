# 0. (critical) build stdlib 

If you don't do this, you will be testing an unexpected binary, whatever was in the repo at the time you pulled.

```
cd language/stdlib
cargo run
```
# 1. (optional) build the project

If you skip this step it will appear like your local hangs on the next step, because it will build binaries silently. If you do it this way you will get feedback.

```
cargo build --all --bins --exclude cluster-test
```

Build the Move stdlib NOTE: Unclear this needs to be done if `cargo build --all` ran
```
cd language/stdlib
cargo run --release
```

# 2. start swarm with `libra-swarm`

From project root:

cargo run -p libra-swarm -- [libra-node binary path] -c [storage] -n [number of nodes to simulate]
- note the `-c <path for persistent storage for configs, logs, db>` otherwise you will get a temp folder and all logs erased on exit.


`cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c swarm_temp/`

To start swarm with a client in same terminal, pass the `-s` and `--cli-path` to cli binary.
```
cd ~/libra/ && cargo build -p libra-node -p cli && NODE_ENV="stage" cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/libra/swarm_temp -n 1 -s --cli-path target/debug/cli
```

# 3. Use the `alice` mnemonic to connect

Which can be found in: 

`fixtures/mnemonic/alice.mnem`

```
talent sunset lizard pill fame nuclear spy noodle basket okay critic grow sleep legend hurry pitch blanket clerk impose rough degree sock insane purse
```
## Connect a client separately

You must now start a CLI client. To do so in a separate process follow the instructions in the output above. Something like: 
```
cli -u http://localhost:35553 -m "/root/libra/swarm_temp/mint.key" --waypoint 0:9b41849d125394dba0f60fd7eb2e8883a52c43a46a1d64de9a5f4ca8ff7da75b --chain-id 4
```

if succeed, you can run `help` in `Libra%`

# 3. create test accounts

For testing we want to mock 2 accounts, and a transfer between them, before doing the redeem function.

```
# create account LOCALLY. No on-chain state is created with this operation. The account will not exist if queried, or tx submitted on behalf of.
libra% account create
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:36 testsuite/cli/src/libra_client.rs:268 Verified version change to: 187
Created/retrieved account #0 address c497c9396932b9fa9e5b57bcd86e5150

#mint to account and create on-chain state.
Note: minting does not work on 0L libra-swarm, this was disabled. Account state can only be created by submitting a miner proof.

#query the balance
libra% query balance 0
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:55 testsuite/cli/src/libra_client.rs:268 Verified version change to: 236
Created/retrieved account #1 address 3c915db6e17fb6dff408241269ef575b

#save a mnemonic file
libra% account write ./my.mnemonic
```

# 4. Mine

You will mine the first block using 0L miner in a new terminal window, while keep the Libra client shell open in another window.

## create an account

1. Use `miner keygen` to generate a new account. Note the `mnemonic` and `auth key`.

2. Update the `miner.toml` file with the `node port` from the libra-swarm cli printouts, plus the address from the auth `key you` created in step 1 above.


## Mine genesis proof

Delete the `blocks` directory from /miner/.

NOTE: you need to observe the `waypoint` provided in the CLI prints when you started libra-swarm

`cargo run genesis --release  -- --waypoint 0:<waypoint used to start cli >`

You will be asked for a mnemonic, this is the mnemonic saved from step 1 above.

Once the first block has been mined the process will exit.

This will print out a command which will be used for the `onboarding transaction`.

## Onboarding
You must submit the data from the first block on-chain. The account likely has not been initialized, so an existing account must send an `onboarding transaction`.

Copy paste this into the shell and push enter.

You should see a succeeded message.

Now you can start ol-miner again to miner subsequent blocks.

`cargo run --release -- start --waypoint 0:<waypoint used to start cli >`

This seems to panic on tx failure frequently.

You can run 
`cargo run --release -- submit --waypoint 0:<waypoint used to start cli > --height x` to submit an already mined block.

Debugging the reason for the tx submission failures/ error handling is the current work. 

# Debugging

Use these instructions to debug https://github.com/OLSF/libra/wiki/Debugging-account-state

# Troubleshooting

1. Json-rpc errors when trying to query or submit transactions to libra-node.

If libra-node has been updated on your branch you may need to rebuild libra-node. A json-rpc transaction that didn't have the corresponding method on the libra-node would appear as:

```
Message:  called `Result::unwrap()` on an `Err` value: Failed to query Oracle Upgrade with error: JsonRpcError { code: -32601, message: "Method not found", data: None }
Location: ol-cli/src/node/chain_info.rs:129
```