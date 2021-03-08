# Things you will need:

- A unix host machine, with a fixed IP address
- The IP address of said machine.

# This is what happens next:
## Set up a host
0. Typically a cloud service (These instructions target Debian distributions, e.g. Ubuntu)
1. You'll want ssh access to host
2. You'll want to use `screen` or `tmux` to persist the terminal session
3. (optional) if you are building from source follow this guide to set-up host: 0L Dependencies
4. TBD: Download the binaries onto the host (`cli`, `miner`, `node`)

## Catch up to the network state, with a `fullnode`

You do not need an account for this step, you are simply syncing the database.

0. Restore from a backup waypoint (to sync faster). Follow this guide: https://github.com/OLSF/epoch-archive
1. Start a fullnode to sync to the network: `cd ~/libra/ && make daemon`

** You can start the next steps while your node is catching up **

## Generate an account
Before you start: have the fixed IP address of your node.

0. Generate new keys and account: `miner keygen`. Keys are not saved anywhere. Run as many times as you like. 
1. Run the validator onboarding wizard: `miner val-wizard`

-- (NOTE to devs: This will overwrite the node.yaml file)

2. Send the account.json to someone that has gas and can execute account creation transaction for you.
3. Wait until the next `epoch` (every day approximately 20:00 GMT).

## Start Mining
1. 

## Become a Validator node
Once the network is synced and sufficient mining has been done (20 proofs per epoch/day), you are elegible to enter validator set.

Once in the validator set, the node can connect to other validators and sign blocks.

0. On the next epoch, change from Fullnode mode to Validator mode, by changing the node.yaml file:

```
cp node.yaml fullnode.node.bak.yaml
cp validator.node.yaml node.yal
make daemon
```


# Fullnode setup

## 0. Get executables. 

If you are on Ubuntu, download the files here:  [URL]

### Alternatively build from source: 
git clone [url]
make bins

## 1. Restore a backup

The Epoch Archive {URL} contains backups of recent checkpoints in the ledger (Waypoints), which will allow you catch up within minutes. Catching up from genesis is an option, but will take several days.

## 2. Start the fullnode

You will want to run this in the background. You can do so with a background process or with a daemon

### Simplest option:

`exec libra-node &> node.log`

Then you can follow the logs
`tail -f node.log

### Correct option:

Daemons are usually done on ubuntu with `systemd`

TODO: Tools to make the template from systemd, and place in correct folder.


# Validator configs

## Run the validator wizard

### Preparation:

- The fixed IP address of your node.

# Wishlist
```
> snapd install 0l-node 0l-cli

// starts a node in background
> 0l fullnode

// creates configs on the node
> 0l val-wizard

// give an account.json to someone to send an intialization transaction
[send transaction]

// once transaction goes through, start mining
> 0l miner start

// You will become a validator on the next epoch boundary (every day at approximately 6pm ET)
```

