
# Connect a client to debug-net

1. You need a validator ip address which you will use to connect. Can be `localhost` if running from node (Use port 8080)
2. Waypoint: you can start with the genesis waypoint if you are within 100 epochs of genesis, otherwise provide a more recent waypoint.
3. Chain Id: `7` for experimental or `4` for swarm

```
cargo run -p cli -- -u http://localhost:8080 --chain-id <id> --waypoint <waypoint>
```

## Example commands

### check account state
`query account_state <account>` or `q as <account>`

### check account balance
`query balance <account>` or `q b <account>`

### check miner state
`ol miner_state <account>`




