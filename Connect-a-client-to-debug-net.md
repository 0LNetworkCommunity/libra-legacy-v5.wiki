
# Connect a client to debug-net

1. You need a validator ip address which you will use to connect. (Use port 8080)
2. Waypoint: you will start with the genesis waypoint if you've recently launched a debug-net.

For example:
```
cargo run --bin cli -- -u http://142.93.191.147:8080 --waypoint 0:6401d103978d00701565cf360f1cf6b26f203e8e59f3084cb758d3df69949147
```

