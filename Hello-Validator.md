# Motivation

This guide will help you to setup your validator on the 0L network. Welcome!

the `ol` program is the entry point for a number of 0L apps. In particular `ol onboard` can step through many of the event in the process of setting up a validator node.

# Requirements

- A unix host machine with internet connection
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

8. Run the onboarding tool: `ol onboard --next -t` 

    Please save your account number and mnemonic. Write down the mnemonic, no one can help you if you lose it :/

9. In the prompts, add your mnemonic, confirm your IP and generate the fun statement. You're now mining your first proof, hurray! (will take around 10-15mins). 

10. The account manifest generated source is printed. Default for root is saved : `"/root/.0L/account.json"`. The account.json can be used to submit an account creation transaction on-chain. Someone with an existing account (with GAS) can do this for you.

You should see:

`Onboarding stage at exit: ValConfigsOk`

11. Fast forward to the recent state of ledger by restoring a backup: `ol onboard --next -t` or optionally `ol restore`

You should see:

`Onboarding stage at exit: DbRestoredOk`

12. Start the full node: `cargo r onboard --next -t` or  optionally `libra-node --config fullnode.node.yaml`

`Onboarding stage at exit: FullnodeIsRunning`

13. Check your logs. `tail -f ~/.0L/logs/node.log`

When the sync is ongoing, you'd see something like this:

======================================  round is 17897\
======================================  round is 17898\
======================================  round is 17899

You might see some network errors due to drops, but should again see round numbers. 

