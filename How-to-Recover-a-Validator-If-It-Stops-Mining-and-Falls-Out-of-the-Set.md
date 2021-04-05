
# Overview

If a validator stops mining for some reason and does not mine at all during an epoch, then it will be jailed and removed from the validator set. This page contains instructions for how to get the node back into the validator set.

There are two parts to getting a node back into the validator set. First you must start mining again for one epoch, second, you must run the node as a full node until it's back in the validator set to keep your DB caught-up with blockchain state. Finally you must restart the node as a validator once proofs have been mined for an epoch and it is un-jailed.

# First Step -- The Miner

While your node is recovering, the easiest thing to do is to set your miner up to mine against a different validator. To do so, open `0L.toml` in the .0L folder and edit the "upstream_nodes" entry to include another validator, including the port number. For instance:

`upstream_nodes = ["http://167.172.248.37:8080/"]`

Now restart the miner with the --backup-url flag, like this:

`miner start --backup-url`

# Second Step -- The Node

Libra does not support a node easily changing between being a validator and a full node. You must manually make some configuration changes and restart the node. To do this, create a config file for the full node from this template: https://github.com/OLSF/epoch-archive/blob/main/fullnode_template.node.yaml ... and then modify the --config path in the ExecService entry in /.0L/libra-node.service, to point to that.

Finally, you can restart your node:

`make daemon`

You will know that your full node is syncing and catching up if you periodically see entries like this in the log file: 

"======================================  round is 219784"

# Final Step -- Restart as validator






