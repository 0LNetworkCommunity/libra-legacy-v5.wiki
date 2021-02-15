
## Start a swarm

```
cargo build -p libra-node -p cli && NODE_ENV="test" cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/libra/swarm_temp  -n 1 -s --cli-path target/debug/cli
```

When prompted for mnemonic you can use `/fixtures/mnemonic/alice.mnem`

## Run the miner, connecting to swarm

In another terminal:

From the project root (important):
` NODE_ENV="test" cargo run -p miner -- swarm`