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

# Repro With Devnet Nodes

## Generate a state snapshot

Try to create a state snapshot, accessing the backup-service of a remote.

`cargo run --release -p backup-cli --bin db-backup -- one-shot backup --backup-service-address http://157.230.15.42:6186 state-snapshot --state-version 39170318 local-fs --dir ~/epoch-archive/`

Fails with error:
2021-02-15T15:09:13.011788Z [main] ERROR storage/backup/backup-cli/src/bin/db-backup.rs:125 main_impl() failed: State snapshot backup failed: request or response body error: error reading a body from connection: unexpected EOF during chunk size line
