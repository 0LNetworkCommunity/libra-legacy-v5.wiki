
# Connect a client to debug-net

1. You need a validator ip address which you will use to connect. (Use port 8080)
2. Waypoint: you will start with the genesis waypoint if you've recently launched a debug-net.

For example:
```
cargo run --bin cli -- -u http://104.131.20.59:8080 --waypoint 0:1262d8508461cdfacf5792c8136d5c8401de73fe754dea33edff53d7f610144a
```

