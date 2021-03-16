# Things you will need:

- A unix host machine, with a fixed IP address
- The fixed IP address of the machine

# This is what happens next:
## Set up a host
1. Typically a cloud service you have `ssh` access to(these instructions target Debian distributions, e.g. Ubuntu)
2. You'll want to use `screen` (or `tmux`) to persist the terminal session. `screen -S build`
3. Build from source and install binaries: `cd </path/to/libra/source/> && make bins`

## Catch-up to the network state, with a `fullnode`

You do not need an account for this step, you are simply syncing the database.

1. Restore from a backup waypoint (to sync faster). Follow this guide: https://github.com/OLSF/epoch-archive
2. Start a fullnode to sync to the network: `cd </path/to/libra/source/> && make daemon`

**You can start the next steps while your node is catching up**

## Generate an account

(In-depth guide here: https://github.com/OLSF/libra/wiki/Account-creation-for-validators)

Before you start: have the fixed IP address of your node.

1. Generate new keys and account: `miner keygen`. Keys are not saved anywhere. Run as many times as you like. 
2. Run the validator onboarding wizard: `miner val-wizard`
3. Send the account.json to someone that has gas and can execute account creation transaction for you.
4. Backup your files: `cp -r ~/.0L/* ~/.0L/init-backup/`
5. Wait until the next `epoch` (every day approximately 00:00 GMT).

## Start Mining
Before you start: You will need your mnemonic, and to use `screen` or `tmux` on your node.

1. Start a new screen session: `screen -S miner` (or connect to an existing one with `screen -rd node`
2. Start the miner `miner start` 

## Become a Validator node
Once the network is synced and sufficient mining has been done (20 proofs per epoch/day), you are eligible to enter validator set.

Once in the validator set, the node can connect to other validators and sign blocks.

1. On the next epoch, change from Fullnode mode to Validator mode, by changing the node.yaml file:

```
cp node.yaml fullnode.node.bak.yaml
cp validator.node.yaml node.yal
make daemon
```
