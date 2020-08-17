1. If you have an existing version of the Libra service running, make sure to stop it:

```
sudo service libra-node stop
```

2.  Prepare home directory. 
```
cd ~
```
- Backup your data in `~/node_data`.
```
tar -cvf bakup_node_data.tar ~/node_data
```
- You will need an empty ~/node_data, with a subdirectory ~/node_data/blocks/, also empty.
```
rm -f node_data/blocks/*.json
rm -f node_data/*.json
```
- Optional: And in /node_data/ place:
  * the previous miner.toml 
  * the previous github_token.txt

3. Checkout the tag https://github.com/OLSF/libra/releases/tag/v3.0.4. You will most likely want to back up your version of validator_utils/libra-node.service before checking out the tag, and then replace that file in the newly checked-out repository.
```
cd ~/libra
git fetch --all
git checkout v3.0.4
```


4. Reinstall the dependencies. run from ~/libra/util/ run `make deps`. You will need two new dependencies for some of the data manipulation: `[jq](https://stedolan.github.io/jq/)` and `[rq](https://github.com/dflemstr/rq)`
- Note the make file is installing `rq` from the github binaries: you can also build from crates.io.
```
cd ~/libra/util/
make deps
```

5. compile the release. from ~/libra/util run `make compile`.
```
make compile
```

6. Edit the old miner.toml file make sure your miner.toml has the following fields:
- profile.ip: the ip address of your node. e.g. `ip = "192.168.0.1"`
- profile.account: your account hex. e.g. `account = "12345"`
- chain_info.chain_id: "experimental" e.g. `chain_id =  "experimental"` *important must say experimental*

7. Mine a new block_0.json. from ~/libra/util, you can now run `make miner-genesis`  and this will mine your block_0.json, and 
```
make miner-genesis 
```
8. Register. from ~/libra/node_data, run `make -f ~/libra/util register`
```
make -f ~/libra/util/Makefile register
```