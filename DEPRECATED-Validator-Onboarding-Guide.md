# Things you will need:

- A unix host machine, with a fixed IP address
- The fixed IP address of the machine

# This is what happens next:


## Set up a host
These instructions target Ubuntu.

1. Set up a cloud service you have `ssh` access to. 
2. You'll want to use `screen` (or `tmux`) to persist the terminal session of the building. `screen -S build`, then you can rejoin the session with `screen -rd build`
3. Clone this repo: 

`git clone https://github.com/OLSF/libra.git`

4. Config dependencies: 

`cd </path/to/libra/source/> && . util/setup.sh` 

For more details: https://github.com/OLSF/libra/wiki/OS-Dependencies

5. Build the source and install binaries:

`cd </path/to/libra/source/> && make bins`

## Catch-up to the network state, with a `fullnode`

You do not need an account for this step, you are simply syncing the database.

1. Restore from most recent backup in epoch-archive: `ol restore`
2. `libra-node --config <HOME>/.0L/fullnode.node.yaml`

**You can start the next steps while your node is catching up**

## Generate an account

(In-depth guide here: https://github.com/OLSF/libra/wiki/Account-creation-for-validators)

Before you start: have the fixed IP address of your node, and a fun personal statement to place in your first proof.

1. Generate new keys and account: `miner keygen`. Run as many times as you like, and choose a mnemonic. **Mnemonic and keys are not saved anywhere, write them down now**. 

2. Run the validator onboarding wizard, and answer questions: 

Run the onboarding tool: `ol onboard --next -t` 

Or directly
`miner val-wizard`

3. Send the `~/.0L/account.json` to someone that has GAS and can execute the account creation transaction for you.
4. Backup your files: `cp -r ~/.0L/* ~/.0L/init-backup/`
5. Wait until the next `epoch` (every day approximately 00:00 GMT). You'll receive GAS and be able to start mining.

## (Onboarder instructions) Sending Transaction

1. Copy the `account.json` to your local node.
2. Sumbit tx with `txs` app:
`txs create-validator <path/to/json>

Troubleshooting: If there is an issue with sequence_number out of sync. Retry the transaction.

## Fast forward to the recent state 

Speed up the sync of ledger by restoring a backup: 
```
> ol onboard --next -t
# you should see:
Onboarding stage at exit: DbRestoredOk
```
Alternatively, do: `ol restore`.

## Start the full node: 

```
> ol onboard --next -t
# you should see:
Onboarding stage at exit: FullnodeIsRunning
```

Alternatively: `libra-node --config fullnode.node.yaml`

13. Check your logs. `tail -f ~/.0L/logs/node.log`

When the sync is ongoing, you'd see something like this:

======================================  round is 17897\
======================================  round is 17898\
======================================  round is 17899

You might see some network errors due to drops, but should again see round numbers. 


## Start Mining
Before you start: You will need your mnemonic, and to use `screen`.

1. Run the miner within its own `screen` session: `screen -S miner` (or connect to an existing one with `screen -rd miner`)
2. Start the miner `miner start`, enter your mnemonic.

## Become a Validator node

Once the network is synced and sufficient mining has been done (20 proofs per epoch/day), you are eligible to enter validator set.

Once in the validator set, the node can connect to other validators and sign blocks.

1. On the next epoch, change from `fullnode` mode to `validator` mode, by changing the node.yaml file:

```
cp node.yaml fullnode.node.bak.yaml
cp validator.node.yaml node.yaml
make daemon
```

