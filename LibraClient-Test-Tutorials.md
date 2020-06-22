1. build the project
```
cargo build --all --bins --exclude cluster-test
```

Build the Move stdlib
```
cd language/stdlib
cargo run --release
```

2. start swarm

```
cargo run -p libra-swarm -- -l
```
You must now start a CLI. To do so in a separate process follow the instuctions in the output above. Something like: 

To run the Libra CLI client in a separate process and connect to the validator nodes you just spawned, use this command:

```
cargo run --bin cli -- -u http://localhost:58729 -m "/var/folders/0s/7kz0td0j5pqffbc143hq52bm0000gn/T/bbf65f7785477a9bcaf607d35b6a3902/mint.key" --waypoint 0:97adc65e0b34449658b7301c9d5f3574b308de
```
Note: `http://localhost:58729` and `/var/folders/0s/7kz0td0j5pqffbc143hq52bm0000gn/T/bbf65f7785477a9bcaf607d35b6a3902/mint.key` are generated randomly, you have to replace them with yours. 

or you can start libra-swarm with a shell, with the -s arg

```
cargo run -p libra-swarm -- -s -l
```


if succeed, you can run `help` in `Libra%`

3. create test accounts

For testing we want to mock 2 accounts, and a transfer between them, before doing the redeem function.

```
libra% a c
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:36 testsuite/cli/src/libra_client.rs:268 Verified version change to: 187
Created/retrieved account #0 address c497c9396932b9fa9e5b57bcd86e5150
libra% a m 0 100 GAS
>> Minting coins
"mint.mv"
Mint request submitted
libra% a c
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:55 testsuite/cli/src/libra_client.rs:268 Verified version change to: 236
Created/retrieved account #1 address 3c915db6e17fb6dff408241269ef575b
```
4. send a transfer transaction
```
libra% t 0 1 10 GAS
>> Transferring
"peer_to_peer_with_metadata.mv"
Transaction submitted to validator
To query for transaction status, run: query txn_acc_seq 0 0 <fetch_events=true|false>
```
5. Send Vdf proof
```
libra% ol s 0 aa 100 001eef1120c0b13b46adae770d866308a5db6fdc1f408c6b8b6a7376e9146dc94586bdf1f84d276d5f65d1b1a7cec888706b680b5e19b248871915bb4319bbe13e7a2e222d28ef9e5e95d3709b46d88424c52140e1d48c1f123f2a1341448b9239e40509a604b1c54cc6c2750ae1255287308d7b2dd5353bae649d4b1bcb65154cffe2e189ec6960d5fa88eef4aa4f1c1939ce8b4808c379562a45ffcda8c502b9558c0999a595dddc02601e837634081977be9195345fae0e858b2cf402e03844ccda24977966ca41706e84c3bf4a841c3845c7bb519547b735cb5644fb0f8a78384827a098b3c80432a4db1135e3df70ade040444d67936b949bd17b68f64fde81000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001
```
