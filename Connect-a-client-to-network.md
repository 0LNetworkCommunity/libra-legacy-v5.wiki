
# Connect a client to debug-net

1. You need a validator ip address which you will use to connect. (Use port 8080)
2. Waypoint: you will start with the genesis waypoint if you've recently launched a debug-net.

For example, from within the node:
```
cargo run --bin cli -- -u http://localhost:8080 --waypoint 0:748d5ac58ba11e5b620630d7debe9bd32e9a58bbe63cf129dc80f2c810aa6733
```

## example commands

### check account state
`query account_state <account>` or `q as <account>`

### check account balance
`query balance <account>` or `q b <account>`

### check miner state
`ol miner_state <account>`




