

1. Start Swarm

```
cd ~/libra/

cargo build -p libra-node -p cli && cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/libra/swarm_temp -n 3 -s --cli-path target/debug/cli

```

2. Send a noop demo transaction as `alice`


```
cargo r -p txs -- --swarm-path=../swarm_temp/ --swarm-persona=bob demo
```


3. Send an account creation tx from `alice`, for `eve`

```
cargo r -p txs -- --swarm-path=../swarm_temp/ --swarm-persona=alice create-validator -f ./fixtures/onboarding/eve_init_test.json
```

4. Relay

4.1. save a noop test transaction, by bob

```
cargo r -p txs -- --swarm-path=../swarm_temp/ --swarm-persona=bob --save-path ./noop_tx.json --no-send demo
```

4.1. submit as alice