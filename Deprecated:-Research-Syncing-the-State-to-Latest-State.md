# Motivation

A new validator being onboarded or a full node has to verify and synchronize to the 0L ledger state.  

# Problems

1. Faster Sync: sync the state from a later waypoint [[Link](https://github.com/OLSF/libra/wiki/Fast-Sync-Tools-(WIP))]

2. Sync and verify the ledger state from the genesis 

# Approaches for Faster Sync (1) [WIP]

1. Generate a genesis at a later waypoint and sync the ledger [GS, SM]

2. Archives of 0L database at different block heights and use the archieve to retrieve the state.[Epoch achieve Repo](https://github.com/OLSF/epoch-archive) [LG, KN] - the ledger is unable to query the state due to missing epochs.  

3. Using a waypoint without genesis. Possible, [see comments](https://github.com/diem/diem/blob/master/docker/compose/public_full_node/public_full_node.yaml#L11)

# Approaches for Sync (2) [WIP]

1. The state sync fails with the execution engine - possibly learn about the state changes with oracle upgrades to confirm if the write sets differ. 

2. Take a pull from upstream - potentially fixed issue. ConsensusDB and State-sync modules have to be updated


# References
1. https://github.com/diem/diem/tree/master/specifications/state_sync#waypoint-sync

# Investigations to be done

### Fullnode sync from genesis:
- [x] Test if the sync works on Devnet after an upgrade has occurred.

-- Result: on Devnet, syncing working fine after an upgrade

- [x] Test in Prod if validator node.yaml allows connection to fullnode network. 

-- Result: a node.yaml made for validators cannot connect to fullnodes and sync, even with fullnode network settings.

- [ ] Test in Prod if fullnode can connect to multiple validators on fullnode network (port 6179). **(blocking on validators setting configs)** https://github.com/OLSF/libra/wiki/Enable-Full-node-networking-on-validator-node

- [ ] Test the sync from genesis using upstream 1.1.0 (OLv5). **(Blocking on OLv5 merge)**


### Fullnode sync from advanced waypoint:
- [x] Test on Prod if backup-cli can bootstrap database. Result: can bootstrap database and sync, but there is issue with cli queries `discontinuity in epochs`
- [ ] Test on Prod if backup-cli can bootstrap database with continuous snapshot from epoch 0 to present.