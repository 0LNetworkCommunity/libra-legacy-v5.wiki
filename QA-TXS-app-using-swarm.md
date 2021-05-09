

1. Start Swarm

Note the location of the swarm temp file path, in this example: `~/swarm_temp`.
```
cd ~/libra/

cargo build -p libra-node -p cli && cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/swarm_temp -n 3 -s --cli-path target/debug/cli

```

2. Send a noop demo transaction as `alice`

Note: that you are using the same swarm temp path as above

```
cd ~/libra/

cargo r -p txs -- --swarm-path=~/swarm_temp/ --swarm-persona=alice demo
```


3. Send an account creation tx from `alice`, for `eve`

```
cd ~/libra/

cargo r -p txs -- --swarm-path=~/swarm_temp/ --swarm-persona=alice create-validator -f ./fixtures/onboarding/eve_init_test.json
```

4. Relay

This transaction will appear with bob's signature and apply changes to `bob` account. However `alice` will be submitting it. The use case is if bob's machine which signs cannot or prefers not to connect (e.g. or bob would like to sign from an offline computer/device, or in onboarding cases).

4.1. save a noop test transaction, by `bob` for `alice` to later send

```
cd ~/libra/

cargo r -p txs -- --swarm-path=./swarm_temp/ --swarm-persona=bob --save-path ./noop_tx.json --no-send demo
```

4.1. submit as `alice`
```
cd ~/libra/

cargo r -p txs -- --swarm-path=./swarm_temp/ --swarm-persona=bob relay --relay-file ./noop_tx.json
```
