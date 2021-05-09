
## Start a swarm

Note: the path to swarm files, in this example: ~/swarm_temp
```
cargo build -p libra-node -p cli && NODE_ENV="test" cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/swarm_temp  -n 1 -s --cli-path target/debug/cli
```
## Run the miner, connecting to swarm

In another terminal:

` NODE_ENV="test" cargo run -p miner -- --swarm-path=~/swarm_temp --swarm-persona=alice start`