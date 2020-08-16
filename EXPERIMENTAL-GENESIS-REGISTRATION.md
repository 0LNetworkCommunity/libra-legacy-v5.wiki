1. If you have an existing version of the Libra service running, make sure to stop it:

`sudo service libra-node stop`

2.  Prepare home directory. 
- Backup your data in `~/node_data`.
- You will need an empty ~/node_data, with a subdirectory ~/node_data/blocks/, also empty.
- And in /node_data/ place:
-- the previous miner.toml 
-- the previous github_token.txt

3. Checkout the tag https://github.com/OLSF/libra/releases/tag/v3.0.4. You will most likely want to back up your version of validator_utils/libra-node.service before checking out the tag, and then replace that file in the newly checked-out repository.

4. Reinstall the dependencies. run from ~/libra/util/ run `make deps`. You will need two new dependencies for some of the data manipulation: `[jq](https://stedolan.github.io/jq/)` and `[rq](https://github.com/dflemstr/rq)`
- Note the make file is installing `rq` from the github binaries: you can also build from crates.io.

5. compile the release. from ~/libra/util run `make compile`.

6. (optional) Create new keys. You can use a previous mnemonic (no need to generate a new keygen). Optionally can also generate all new keys from ~/libra/utils/ `make keygen`. This will also create a new miner.toml file in the correct format, but you must update the fields as below.

7. Edit the old miner.toml file make sure your miner.toml has the following fields:
- profile.ip: the ip address of your node.
- profile.account: your account hex.
- chain_info.chain_id: "experimental" *important must say experimental*

8. Mine a new block_0.json. from ~/libra/utils, you can now run `make miner-genesis`  and this will mine your block_0.json, and 

9. Register. from ~/libra/utils, run `make register`