# Things you will need:

- A unix host machine, with a fixed IP address
- The fixed IP address of the machine

# This is what happens next:
## Set up a host
0. Typically a cloud service (these instructions target Debian distributions, e.g. Ubuntu)
1. You'll want `ssh` access to the host
2. You'll want to use `screen` or `tmux` to persist the terminal session
3. (optional) if you are building from source follow this guide to set-up host: 0L Dependencies
4. TBD: Download the binaries onto the host (`cli`, `miner`, `node`)

## Catch-up to the network state, with a `fullnode`

You do not need an account for this step, you are simply syncing the database.

0. Restore from a backup waypoint (to sync faster). Follow this guide: https://github.com/OLSF/epoch-archive
1. Start a fullnode to sync to the network: `cd ~/libra/ && make daemon`

**You can start the next steps while your node is catching up**

## Generate an account

(In-depth guide here: https://github.com/OLSF/libra/wiki/Account-creation-for-validators)

Before you start: have the fixed IP address of your node.

0. Generate new keys and account: `miner keygen`. Keys are not saved anywhere. Run as many times as you like. 
1. Run the validator onboarding wizard: `miner val-wizard`
2. Send the account.json to someone that has gas and can execute account creation transaction for you.
3. Wait until the next `epoch` (every day approximately 20:00 GMT).

## Start Mining
Before you start: You will need you mnemonic, and to use `screen` or `tmux` on your node.

0. Start a new screen `screen -S miner` (or connect to an existing one with `screen -rd node`
1. Start the miner `miner start` 

## Become a Validator node
Once the network is synced and sufficient mining has been done (20 proofs per epoch/day), you are eligible to enter validator set.

Once in the validator set, the node can connect to other validators and sign blocks.

0. On the next epoch, change from Fullnode mode to Validator mode, by changing the node.yaml file:

```
cp node.yaml fullnode.node.bak.yaml
cp validator.node.yaml node.yal
make daemon
```
