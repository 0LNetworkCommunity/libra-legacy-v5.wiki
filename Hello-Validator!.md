# Motivation

This guide will help you to setup your validator on the 0L network. Welcome!

# Requirements

- A unix host machine
- The fixed IP address of the machine
- A fun statement you want to add on your first proof

# Setting up

These instructions target Ubuntu.

1. Set up a cloud service you have `ssh` access to.
2. You'll want to use `screen` (or `tmux`) to persist the terminal session of the building. `screen -S build`, then you can rejoin the session with `screen -rd build`
3. Clone this repo: `git clone https://github.com/OLSF/libra.git`
4. Go to Libra repo: `cd libra` 
5. Pull the latest code: `git fetch && git checkout v4.2.8 -f`
6. Config dependencies: `make deps`

   If you want to install make: `apt install make`. For more details: https://github.com/OLSF/libra/wiki/OS-Dependencies. You might need to `source $HOME/.cargo/env` and re-run `make deps` to install cargo packages

7. Build the source and install binaries: `make bins`. This will take some time - brew your coffee while your code builds

8. Run the onboarding tool: `cd ol-cli && cargo r onboard --next -t` 

    Please save your account number and mnemonic. Write down the mnemonic, no one can help you if you lose it :/

9. In the prompts, add your mnemonic, confirm your IP and generate the fun statement. You're now mining your first proof, hurray! (will take around 10-15mins). 

10. The account manifest generated source is printed. Default for root is saved : `"/root/.0L/account.json"`. The account.json can be used to submit an account creation transaction on-chain. Someone with an existing account (with GAS) can do this for you.

10. 



----------------------------------------------------------------Tests in Progress ------------------------------------


7. Send the `~/.0L/account.json` to someone that has GAS and can execute the account creation transaction for you.

8. Welcome to the network.

## Catch-up to the network state, with a `fullnode`

You do not need an account for this step, you are simply syncing the database.

1. Restore from a backup waypoint (to sync faster). Follow this guide: https://github.com/OLSF/epoch-archive
2. Start a fullnode to sync to the network: `cd </path/to/libra/source/> && make daemon`

**You can start the next steps while your node is catching up**

## Generate an account

(In-depth guide here: https://github.com/OLSF/libra/wiki/Account-creation-for-validators)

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
