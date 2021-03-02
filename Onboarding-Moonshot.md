# Things you will need:

- A unix host machine, with a fixed IP address
- The IP address of said machine.

# TL;DR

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

# This is what happens next:

## First you'll be a Fullnode
0. Download the code onto a host.
1. Restore from a backup waypoint (to sync faster)
2. Start a Fullnode, to sync to the network.
-- You can start the next steps while your node is catching up.

## Next you'll become a Validator node
3. Run the Validator Wizard
- This makes keys, produces a delay proof, and creates a bunch of files and configs for the node.
4. You need someone to send a transaction to your account.
5. Start a miner
6. On the next epoch, change from Fullnode mode to Validator Mode.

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



