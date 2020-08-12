## New Home
Your home will be ~/node_data. Which should be OUTSIDE the libra codebase.

Note that for the make process to run correctly, your libra folder must be located in your home directory.

- This will have all config files, plus will be the home of libradb

## export NODE_ENV=prod
from anywhere `export NODE_ENV=prod`

## backup
backup all of `my_configs` and `miner`

Most importantly: you must backup the following files:
- miner/miner.toml
- miner/blocks/block_0.json
- my_configs/key_store.json
- github_token.txt

## Pull Code

Pull v3.0.2


## Node_data  files:

Check that you have this structure

node_data/
- blocks/ (new, mkdir)
- blocks/block_0.json (from libra/miner/blocks)
- miner.toml (from libra/miner/miner.toml)
- Makefile (NEW, from libra/validator_utils/Makefile). **Make sure to replace the IP address and auth key with your IP address and auth key in the section near the top**
- github_token.txt (from libra/my_configs/blocks)
- key_store.json (from libra/my_configs/key_store.json)

## There is a `migrate.sh` script, which is a helper to get all files into ~/node_data from where they were originally. If you choose to use it.

## Compile

from ~/node_data/ you can `NODE_ENV=prod make compile`

## Build genesis

from ~/node_data/ you can `NODE_ENV=prod make genesis`

## START NODE

from ~/node_data/ you can `make daemon`

## resume mining
Make screen work for backgrounding and resuming sessions: `screen -S ol`
from ~/node_data/ you can `NODE_ENV=prod miner start`
unhook the terminal with ctrl+a
