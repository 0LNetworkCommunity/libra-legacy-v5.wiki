# 1. build the project

`git checkout miner-tx`

## DON'T SKIP THIS STEP, compile could take 1+ hrs if you do.
```
cargo build --all --bins --exclude cluster-test
```

Build the Move stdlib NOTE: Unclear this needs to be done if `cargo build --all` ran
```
cd language/stdlib
cargo run --release
```

# 2. start swarm with `libra-swarm`

-  from root path enable rust debugging and 
- -n <number of nodes to simulate>
- note the `-c <path for persistent storage for configs, logs, db>` otherwise you will get a temp folder and all logs erased on exit.

```
RUST_LOG="debug" cargo run -p libra-swarm -- -n 4 -l -c ./0_dev_config
```
## Connect a client

You must now start a CLI client. To do so in a separate process follow the instructions in the output above. Something like: 


```
cargo run --bin cli -- -u http://localhost:58729 -m "/var/folders/0s/7kz0td0j5pqffbc143hq52bm0000gn/T/bbf65f7785477a9bcaf607d35b6a3902/mint.key" --waypoint 0:97adc65e0b34449658b7301c9d5f3574b308de
```
Note: `http://localhost:58729` and `/var/folders/0s/7kz0td0j5pqffbc143hq52bm0000gn/T/bbf65f7785477a9bcaf607d35b6a3902/mint.key` are generated randomly, you have to replace them with what was provided in the output of the previous command. 

or you can start libra-swarm with a shell, with the -s arg

```
cargo run -p libra-swarm -- -s -l
```


if succeed, you can run `help` in `Libra%`

# 3. create test accounts

For testing we want to mock 2 accounts, and a transfer between them, before doing the redeem function.

```
#create account LOCALLY. No on-chain state is created with this operation. The account will not exist if queried, or tx submitted on behalf of.
libra% account create
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:36 testsuite/cli/src/libra_client.rs:268 Verified version change to: 187
Created/retrieved account #0 address c497c9396932b9fa9e5b57bcd86e5150

#mint to account and create on-chain state.
libra% account mint 0 100 GAS
>> Minting coins
"mint.mv"
Mint request submitted

#query the balance
libra% query balance 0
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:55 testsuite/cli/src/libra_client.rs:268 Verified version change to: 236
Created/retrieved account #1 address 3c915db6e17fb6dff408241269ef575b

#save a mnemonic file
libra% account write ./my.mnemonic
```

Mine the first block using OL miner in a new terminal window. Keep the Libra client shell open.

First, update the `ol_miner.toml` file with the node port from the Swarm output and the address from the account you created.

Delete the `blocks` directory from ol_miner.

Mine first block with 

`cargo run --release -- start --waypoint 0:<waypoint used to start cli >`

Once the first block has been mined the process will exit.

`cargo run --release -- genesis`

This will print out a command to run in the shell to submit the genesis.

Copy paste this into the shell and push enter.

You should see a succeeded message.

Now you can start ol-miner again to miner subsequent blocks.

`cargo run --release -- start --waypoint 0:<waypoint used to start cli >`

This seems to panic on tx failure frequently.

You can run 
`cargo run --release -- submit --waypoint 0:<waypoint used to start cli > --height x` to submit an already mined block.

Debugging the reason for the tx submission failures/ error handling is the current work. 
