# UX Spec
```
// install binaries
> curl [url/to/setup.sh] | sh

// takes sync data and starts a node in background from epoch-archive data
> 0l fullnode start --fast-forward

// creates configs for the validator, and new keys
> 0l val-wizard --keygen

// give an account.json to someone to send an initialization transaction
[send transaction]

// once transaction goes through, start mining
> 0l miner start

// You will become a validator on the next epoch boundary (every day at approximately 6pm ET)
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

