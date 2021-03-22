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

1. Restore from a backup waypoint (to sync faster). Follow this guide: https://github.com/OLSF/epoch-archive
2. Start a fullnode to sync to the network: `cd </path/to/libra/source/> && make daemon`

**You can start the next steps while your node is catching up**

## Generate an account

(In-depth guide here: https://github.com/OLSF/libra/wiki/Account-creation-for-validators)

Before you start: have the fixed IP address of your node, and a fun personal statement to place in your first proof.

1. Generate new keys and account: `miner keygen`. Run as many times as you like, and choose a mnemonic. **Mnemonic and keys are not saved anywhere, write them down now**. 
2. Run the validator onboarding wizard, and answer questions: 

`miner val-wizard`

3. Send the `~/.0L/account.json` to someone that has GAS and can execute the account creation transaction for you.
4. Backup your files: `cp -r ~/.0L/* ~/.0L/init-backup/`
5. Wait until the next `epoch` (every day approximately 00:00 GMT). You'll receive GAS and be able to start mining.

## (Onboarder instructions) Sending Transaction

1. Copy the `account.json` to your local node.
2. Start `cli` tool (or start with `make client`).
3. Sumbit tx with:

libra% `account cv 0 /full/path/to/account.json`

If there is an issue with sequence_number out of sync. Retry the transaction.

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
cp validator.node.yaml node.yal
make daemon
```
