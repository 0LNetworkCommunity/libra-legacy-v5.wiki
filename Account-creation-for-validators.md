# Before you start

You will need the following:

- A configured machine which will be the validator node. Meaning it can run the latest version of rust, and has a number of [OS Dependencies](https://github.com/OLSF/libra/wiki/OS-Dependencies). For Ubuntu machines use `util/setup.sh`.
- The fixed IP address of the machine.
- A personal statement that you'd like included in your first proof and transaction.

# Background
0L's sybil resistance is based on a 'verifiable delay function' proof-of-work. Every new account must produce a proof through the `miner` app, which can also 'keygen' (generate account addresses, key pairs, and mnemonic).

Validator configurations are complex and require multiple steps. For convenience there is a 'validator wizard' feature of the `miner`app, which can pipeline those steps with some defaults. This document describes that process, which should work for most cases.

Generating keys and completing the wizard is the first step. Next you need the validator configurations committed to the chain.

Like many account based blockchains the account does not exist on-chain until the account is created through a transaction. Since newly created keys don't have and account (nor GAS balances), there is no current way to send that transaction yourself. You will need someone with an account with balance to submit the account manifest on your behalf. Note that for network safety all accounts are rate-limited from sending too many `create_validator` transactions.

# Using Validator Wizard

On the machine with which you intend to run the validator, do the following:

## Checkout branch `OLv4`

`git fetch && git checkout OLv4 -f`

## Run the `miner` package with the `keygen` subcommand.

Run this as many times as you like until you settle on a mnemonic. This mnemonic is permanent, and losing it means losing the account and balance.

`cargo run --release -p miner -- keygen`

## Run the `miner` package with the `val-wizard` subcommand.

Fill in all the questions, and wait for the proof-of-work to complete. Give yourself 30 mins for this step.

Inputs necessary:

- Your mnemonic
- The IP address of the node
- A personal statement.

`cargo run --release -p miner -- val-wizard`

Remember to backup your information in the project home ~/.0L/

## Share your account.json 
Send to someone with a GAS balance that can execute the validator creation transaction.

`cat ~/.0L/account.json`

That person will perform the transaction with the interactive client `cli`, with:

`account create_validator <sender address> /path/to/account.json`

## Now you can start the node

Follow this guide to begin syncing the blockchain (as a `fullnode` initially)
https://github.com/OLSF/libra/wiki/Validator-Onboarding-Guide