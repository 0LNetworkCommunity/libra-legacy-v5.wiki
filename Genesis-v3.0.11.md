0. Stop libra-node daemon.
```
service libra-node stop
```

4. Remove previous databases

The previous database will fail if you try to run libra-node with it.
```
rm -rf ~/node_data/libradb
rm ~/node_date/key_store.json
```

1. Pull v3.0.11

```
cd libra
git fetch
git checkout v3.0.11
```

2. Compile 

Note: There's no need to do the `register` step, but there's no harm if you do.

```
cd ~/libra/util
make compile
```

3. recreate key storage and run genesis in one step
```
cd ~/libra/util
make init keys genesis
```
4. Check waypoint
You should check node_data/genesis_waypoint.txt, and node_data/miner.toml that it has the waypoint: 0:3c2916b46b1cdd9b67097d1c6b5c89c3362935606a0e5f0db9de4f6d3775461c

```
cat ~/node_data/genesis_waypoint.txt
cat ~/node_data/miner.toml
```

5. Start libra-node daemon

```
cd ~/libra/util/
make daemon
```
