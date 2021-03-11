## Documentation on Past Issues and Possible solutions

### Issue: Miner start throws error as below: 
``    Backlog: resubmitting missing blocks.
The application panicked (crashed).
Message:  called `Result::unwrap()` on an `Err` value: Failed to get state proof with error: JsonRpcError { code: -32000, message: "Server error: Epochs are not consecutive.", data: None }
Location: miner/src/submit_tx.rs:57

Backtrace omitted. Run with RUST_BACKTRACE=1 environment variable to display it.
Run with RUST_BACKTRACE=full to include source snippets.``

**Solution:** It is possible that waypoint that miner is using might be wrong. You can check the waypoint by looking at the logs on miner start. 
``
 Waypoint: No waypoint parsed from command line args. Searching for waypoint in key_store.json
[miner/src/config.rs:46] &value = "xxxxx"
``
If it is not the right one. This needs to be updated in key_store.json under the key: "genesis_waypoint". Update the value for this key with the latest waypoint and restart the miner. 

**Fetching Waypoint:** 
1. Use the waypoint value in restore_waypoint. 
2. If the file is not there, this needs to be fetched from an existing node.  
