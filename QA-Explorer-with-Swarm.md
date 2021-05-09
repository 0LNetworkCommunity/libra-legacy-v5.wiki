## Start a swarm
Remember to export `NODE_ENV="test"`, preferably have your `.bashrc` do this.
Note: the path to swarm files, in this example: ~/swarm_temp
```
cargo build -p libra-node -p cli && NODE_ENV="test" cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/swarm_temp  -n 1 -s --cli-path target/debug/cli
```

## Initialize the 0L.toml, for the 0th address (alice)
`cargo run -p ol-cli -- --swarm-path=~/swarm_temp --swarm-persona=alice init`

## Run the miner, connecting to swarm

In another terminal:

`cargo run -p ol-cli -- --swarm-path=~/swarm_temp --swarm-persona=alice explorer`