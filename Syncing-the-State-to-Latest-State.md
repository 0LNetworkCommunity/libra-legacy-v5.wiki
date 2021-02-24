# Motivation

A new validator being onboarded or a full node has to verify the state and synchronize to the 0L ledger state.  

# Problems

1. Faster Sync: sync the state from a later waypoint [[Link](https://github.com/OLSF/libra/wiki/Fast-Sync-Tools-(WIP))]

2. Sync and verify the ledger state from the genesis 

# Approaches for Faster Sync (1) [WIP]

1. Generate a genesis at a later waypoint and sync the ledger [GS, SM]

Update 24 Feb, 2021: Gokhan is able to write genesis blob, need to test if it can be used to sync the ledger.

2. Archives of 0L database at different block heights and use the archieve to retrieve the state.[Epoch achieve Repo](https://github.com/OLSF/epoch-archive) [LG, KN] - the ledger is unable to query the state due to missing epochs.  

3. Using a waypoint without genesis. Possible, [see comments](https://github.com/diem/diem/blob/master/docker/compose/public_full_node/public_full_node.yaml#L11)

# Approaches for Sync (2) [WIP]

The state sync fails with the execution engine - possibly learn about the state changes with oracle upgrades to confirm if the write sets differ. 

# References
1. https://github.com/diem/diem/tree/master/specifications/state_sync#waypoint-sync