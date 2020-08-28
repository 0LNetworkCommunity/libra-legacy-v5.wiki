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

2. Pull v3.0.13

```
cd libra
git fetch
git checkout v3.0.13 --force
```

Confirm the commit is: 7e8ead95e0c66a35ac6ad20ac857bf171382aa15 ('Merge lg-experiments')

3. Compile 

```
cd ~/libra/util
make compile
```

Note you may way to use `screen` to build all the binaries in the background, so even if you close your terminal you don't lose progress.


```
#create screen to run in background
screen -S ol
cd ~/libra/util
make compile
# <ctrl+a, ctrl+d> to detach, and leave running in background.
# screen -r to reattach
```



4. recreate key storage and run genesis in one step

Note: There's no need to do the `register` step, but there's no harm if you do.

```
cd ~/libra/util
make init keys genesis
```
5. Check waypoint

You should check that all files have the right waypoint: 0:27b79811d48b9db37a2c991c9af15a40a33ca6f732e1e88fdeb65e3b3c4205cb

- node_data/genesis_waypoint.txt
- node_data/key_store.json
- node_data/miner.toml that it has the waypoint: 

```
cat ~/node_data/genesis_waypoint.txt
cat ~/node_data/key_store.json | grep waypoint
cat ~/node_data/miner.toml | grep waypoint
```

6. Start libra-node daemon

```
cd ~/libra/util/
make daemon
```
