0. Stop libra-node daemon.
```
sudo service libra-node stop
```

1. Remove previous databases

The previous database will fail if you try to run libra-node with it.
```
sudo rm -rf ~/node_data/libradb
sudo rm -f ~/node_data/key_store.json
```

2. Pull v3.0.11

```
cd libra
git fetch
git checkout v3.0.11
```

3. Compile 

```
cd ~/libra/util
make compile
```

4. recreate key storage and run genesis in one step

Note: There's no need to do the `register` step, but there's no harm if you do.

```
cd ~/libra/util
make init keys genesis
```
5. Check waypoint
You should check that the waypoint 0:3c2916b46b1cdd9b67097d1c6b5c89c3362935606a0e5f0db9de4f6d3775461c , appears in all the files.

- node_data/genesis_waypoint.txt
- node_data/key_store.json
- node_data/miner.toml that it has the waypoint: 

```
cat ~/node_data/genesis_waypoint.txt
cat ~/node_data/key_store.toml | grep waypoint
cat ~/node_data/miner.toml | grep waypoint
```

6. Start libra-node daemon

```
cd ~/libra/util/
make daemon
```
