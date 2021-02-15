# Objective

A prospective node (full or validator) ordinarily needs to sync from the genesis transaction. This is costly and time consuming. A fast sync would start from a known waypoint.
 
A Node's libra DB needs to be "bootstrapped" at the time of the node starting. This is ordinarily done with a genesis.blob if starting from the beginning of the ledger. If catching up from an advanced waypoint, the DB needs to be bootstrapped some other way.

Backups are a way of bootstrapping the DB. There are 3 types of point-in-time backups:
- Epoch Ending
- Transactions
- State Snapshot

# Backup-cli

The goal of backups is to take the full state of a DB from a fullnode or validator, to accelerate the sync of a new prospective node.
To do this a waypoint and version (blockheight) will be needed.

# WIP
Epoch Ending, and Transaction backups alone (or in combination), are not sufficient for a node to start. Which leaves State Snapshot as an option, however there are errors when attempting this.

## Questions

EpochEnding backups, do not provide enough state for a node to start and join the network.

# Testing with Swarm.

1. Start Swarm

A swarm of one node is sufficient.

`cd ~/libra/  && cargo build -p libra-node -p cli && cargo run -p libra-swarm -- --libra-node target/debug/libra-node -c ~/libra/swarm_temp -n 1 -s --cli-path target/debug/cli `

2. Perform a backup, and a restore.

backup-snapshot:

`cargo run --release -p backup-cli --bin db-backup -- one-shot backup state-snapshot --state-version 13 local-fs --dir ~/libra/swarm_temp/0/db`

restore-snapshot:

`cargo run --release -p backup-cli --bin db-restore -- --target-db-dir ~/libra/swarm_temp/0/db transaction --transaction-manifest ~/libra/swarm_temp/0/db/transaction_37538428-.215e/transaction.manifest local-fs --dir ~/libra/swarm_temp/0/db`
