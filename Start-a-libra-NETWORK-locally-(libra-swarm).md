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

-  from root path enable rust debugging and 
- -n <number of nodes to simulate>
- note the `-c <path for persistent storage for configs, logs, db>` otherwise you will get a temp folder and all logs erased on exit.

```
RUST_LOG="debug" cargo run -p libra-swarm -- -n 4 -l -c ./saved_logs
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

# Debugging Account state and balances

Use libra client with

````
cargo run --bin cli -- -u http://localhost:<port> --waypoint <waypoint>
```
Note the `auth_key` of the miner in question.
Then in the libra shell:
```
query account_state <auth_key>
```

and you will see a result like this:

```
Latest account state is: 
 Account: (
    5942d356f114089d4a46f2f3b0b15b52,
    Some(
        AuthenticationKey(
            [
                23,
                150,
                130,
                76,
                220,
                195,
                171,
                32,
                92,
                37,
                242,
                96,
                225,
                93,
                198,
                112,
                89,
                66,
                211,
                86,
                241,
                20,
                8,
                157,
                74,
                70,
                242,
                243,
                176,
                177,
                91,
                82,
            ],
        ),
    ),
)
 State: Some(
    AccountView {
        balances: [
            AmountView {
                amount: 74,
                currency: "GAS",
            },
        ],
        sequence_number: 0,
        authentication_key: BytesView(
            "1796824cdcc3ab205c25f260e15dc6705942d356f114089d4a46f2f3b0b15b52",
        ),
        sent_events_key: BytesView(
            "01000000000000005942d356f114089d4a46f2f3b0b15b52",
        ),
        received_events_key: BytesView(
            "00000000000000005942d356f114089d4a46f2f3b0b15b52",
        ),
        delegated_key_rotation_capability: false,
        delegated_withdrawal_capability: false,
        role: Empty,
    },
)
 Blockchain Version: 11

```