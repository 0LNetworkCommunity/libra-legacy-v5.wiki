# TL;DR

New fullnodes: follow the `quick start` in https://github.com/OLSF/epoch-archive

# Summary
The backup and restore cycle consists of:

- saving a backup with backup-cli `db-backup`
  - alternatively, taking a backup from the epoch-archive https://github.com/OLSF/epoch-archive
- restore with backup-cli `db-restore`
- Change node.yaml and key_store.json (validators only) with waypoint.


# Example: Syncing from Waypoint 77

The waypoint:
`41315058:71581c9bce01487c2c6d3a81383109f714860675bd835b66eebc02bca513e8e4`

The state-snapshot:

https://github.com/OLSF/epoch-archive/tree/main/state_ver_41315058.6168

In this manifest there are paths that need to be edited for your system: 
````
{"version":41315058,"root_hash":"02fb0ff5241171c7ae33a3de3602edc1ca48502271c98ffb637dea0901aa9c83","chunks":[{"first_idx":0,"last_idx":37,"first_key":"01478988dd38b162ab71a532ed29d32fa3daa93c355ecb8532bf6e86b5371cc6","last_key":"ff79b2ace73b4aa89b39221a5c22d3acf3c01393c928428fa9876fa8d26cfcf2","blobs":"state_ver_41315058.6168/0-.chunk","proof":"/root/epoch-archive/state_ver_41315058.6168/0-37.proof"}],"proof":"/root/epoch-archive/state_ver_41315058.6168/state.proof"}
````

# Restore

You must restore:

- the Waypoint
- at least a single transaction
- a State Snapshot.

## Restore Epoch Waypoint

`make restore-epoch`

## Restore Transaction

`make restore-transaction`

## Restore Snapshot

Using branch `backup-cli` there is a make command, which will use the manifest (and paths within) to restore state:

`make restore-snapshot`

# Node configs
## Fullnodes and Validators: change the node.yaml waypoint

```
base:
    # Update this value to the location you want Diem to store its database
    data_dir: "/root/.0L/"
    role: "full_node"
    waypoint: 
        from_config: "45934438:732ea2e1c3c5ee892da11abcd1211f22c06b5cf75fd6d47a9492c21dbfc32a46"
```

## Validators: change the key_store.json
You must change two fields to the waypoint above: `-oper/genesis-waypoint` and `-oper/waypoint`

```
  "ed32290d9c9812cedc75af8a31ccc92e0e202106c759b18a31422628f374c827-oper/waypoint": {
    "data": "GetResponse",
    "last_update": 1613607659,
    "value": "41315058:71581c9bce01487c2c6d3a81383109f714860675bd835b66eebc02bca513e8e4"
  },
```

# New backups

The examples above use files from epoch-archive

New snapshots can be made with:

```
	cargo run --release -p backup-cli --bin db-backup -- one-shot backup --backup-service-address http://167.172.248.37:6186 state-snapshot --state-version 41315058 local-fs --dir ~/.0L/db
```

Where the IP address above has a node.yaml config which allows connecting to port 6168 for the backup-service. The state version is the absolute blockchain height at the waypoint in question.