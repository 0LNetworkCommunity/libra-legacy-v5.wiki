# Quick start

Do the following steps on the machine you intend to run a validator.

- Checkout branch `OLv4` 
`git fetch && git checkout OLv4 -f`

- Run the `miner` package with the `keygen` subcommand.

Run this as many times as you like until you settle on a mnemonic.

`cargo run --release -p miner -- --keygen`

- Run the `miner` package with the `val-wizard` subcommand.

And fill in all the questions, and wait for the proof-of-work to complete. Give yourself 30 mins for this step.

`cargo run --release -p miner -- --val-wizard`

- Backup your information in the project home ~/.0L/

- Share your account.json 
Send to someone with a GAS balance that can execute the validator creation transaction.

`cat ~/.0L/account.json`


# Backgroun
0L's sybil resistance is based on VDF proof-of-work. Every new account must produce a proof through the `miner` app.
Validator configurations are complex, and require multiple steps. For convenience a the 'validator wizard' function of the miner can pipeline those steps with a number of assumptions.


Like many account based blockchains the account does not exist on-chain until the account is created through a transaction. Since a new account does not have GAS balances, the transaction will fail with insufficient balance, hence the need for another account sending the account.json manifest.

