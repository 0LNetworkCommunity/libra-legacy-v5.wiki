NOTE: This assumes you have done registration successfully, using v3.0.6

## Confirm node_data files

`node_data` will have all config files needed to run a libra-node, plus will be the home of libradb where all the state is stored.

After Registration was done you should have the following files in ~/node_data 

* miner.toml
* github_token.txt
* node.config.toml
* key_store.json
* seed_peers.toml
* blocks/block_0.json


## export NODE_ENV=prod
This is to doubly confirm your node will be running NODE_ENV= prod.
from anywhere `export NODE_ENV=prod` or export it to your bash profile.
`echo export NODE_ENV=prod >> ~/.bashrc` * or wherever your bash profile exists.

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
