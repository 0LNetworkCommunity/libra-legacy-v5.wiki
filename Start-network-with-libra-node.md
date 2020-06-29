Step 1:
Build whole project:
```
cargo build --all --bins --exclude cluster-test
```

Step 2:
Generate config files: (There's several ways to do)
```
cd libra/target/debug
./libra-swarm -l
```

Step 3:
Copy the configs from Libra-swarm's temp home: similar to `/tmp/424eae01f12445fbab8b042705ac4daf`
```
cp -r /tmp/424eae01f12445fbab8b042705ac4daf/0 config 
```

Step 4:
Start network:
```
./libra-node --config config/node.config.toml
```

you can see same logs like
```
Using node config NodeConfig { admission_control: AdmissionControlConfig { address: V4(0.0.0.0:57989), need_to_check_mempool_before_validation: false, max_concurrent_inbound_syncs: 100, upstream_proxy_timeout: 1s }, rpc: RpcConfig { address: V4(0.0.0.0:58001) }, base: BaseConfig { data_dir: "/tmp/424eae01f12445fbab8b042705ac4daf/0", role: Validator, waypoint: FromConfig { waypoint: Waypoint { version: 0, value: HashValue(640ecacfd2447c0b4a44f0bcf596585cf0dec3c2a6ca77b73f5f98e80fbb0d08) } } }, consensus: ConsensusConfig { max_block_size: 1000, contiguous_rounds: 2, max_pruned_blocks_in_mem: 10000, round_initial_timeout_ms: 1000, proposer_type: LeaderReputation(LeaderReputationConfig { active_weights: 99, inactive_weights: 1 }), safety_rules: SafetyRulesConfig { backend: InMemoryStorage, service: Thread } }, debug_interface: DebugInterfaceConfig { admission_control_node_debug_port: 57991, metrics_server_port: 57993, public_metrics_server_port: 57995, address: "0.0.0.0" }, execution: ExecutionConfig { genesis: Some(...), genesis_file_location: "genesis.blob" }Thread, full_node_networks: [], logger: LoggerConfig { is_async: true, chan_size: 256, level: Info }, metrics: MetricsConfig { collection_interval_ms: 1000, dir: "metrics", enabled: false, data_dir: "/tmp/424eae01f12445fbab8b042705ac4daf/0" }, mempool: MempoolConfig { broadcast_transactions: true, shared_mempool_tick_interval_ms: 50, shared_mempool_batch_size: 100, shared_mempool_max_concurrent_inbound_syncs: 100, shared_mempool_min_broadcast_recipient_count: None, max_broadcasts_per_peer: 25, capacity: 1000000, capacity_per_user: 100, system_transaction_timeout_secs: 86400, system_transaction_gc_interval_ms: 180000 }, state_sync: StateSyncConfig { chunk_limit: 250, tick_interval_ms: 100, long_poll_timeout_ms: 30000, max_chunk_limit: 1000, max_timeout_ms: 120000, sync_request_timeout_ms: 60000 }, storage: StorageConfig { address: V4(127.0.0.1:57997), backup_service_port: 57999, dir: "libradb/db", grpc_max_receive_len: Some(100000000), prune_window: None, data_dir: "/tmp/424eae01f12445fbab8b042705ac4daf/0" }, test: Some(TestConfig { auth_key: Some(AuthenticationKey([23, 150, 130, 76, 220, 195, 171, 32, 92, 37, 242, 96, 225, 93, 198, 112, 89, 66, 211, 86, 241, 20, 8, 157, 74, 70, 242, 243, 176, 177, 91, 82])), operator_keypair: Some(KeyPair { private_key: Some(<elided secret for Ed25519PrivateKey>), public_key: Ed25519PublicKey(1a3201a76a32a948bb8b89496d137243df86fddcbac2bec67baaf78a5a36d3d1) }), consensus_keypair: Some(KeyPair { private_key: Some(<elided secret for Ed25519PrivateKey>), public_key: Ed25519PublicKey(7e3c4c48f406240433b116ee1566d19570b4e2a65d8a4264a1f1835715392ca2) }), initialize_storage: true, temp_dir: None, publishing_option: None }), upstream: UpstreamConfig { primary_networks: [5942d356f114089d4a46f2f3b0b15b52], upstream_peers: {}, fallback_networks: [] }, validator_network: Some(NetworkConfig { listen_address: /ip4/0.0.0.0/tcp/58003, advertised_address: /ip4/0.0.0.0/tcp/58003, discovery_interval_ms: 1000, connectivity_check_interval_ms: 5000, enable_remote_authentication: true, discovery_method: Gossip, network_peers: <0 keys>, network_peers_file: "", seed_peers: SeedPeersConfig { seed_peers: {5942d356f114089d4a46f2f3b0b15b52: [/ip4/0.0.0.0/tcp/58003/ln-noise-ik/bc9e1e478585fa19da7e09de7031d1836357969f9807f58c954a4b8c84ed9a77/ln-handshake/0]} }, seed_peers_file: "5942d356f114089d4a46f2f3b0b15b52.seed_peers.toml", identity: FromConfig(IdentityFromConfig { keypair: KeyPair { private_key: Some(<elided secret for PrivateKey>), public_key: [X25519 public key: bc9e1e478585fa19da7e09de7031d1836357969f9807f58c954a4b8c84ed9a77] }, peer_id: 5942d356f114089d4a46f2f3b0b15b52 }), network_id: Validator }) }
INFO 2020-06-29 02:24:20 storage/libradb/src/lib.rs:168 Opened LibraDB at "/tmp/424eae01f12445fbab8b042705ac4daf/0/libradb/db/libradb" in 291 ms
INFO 2020-06-29 02:24:21 execution/executor/src/db_bootstrapper.rs:135 Genesis calculated: ledger_info_with_sigs V0(LedgerInfoWithV0 { ledger_info: LedgerInfo { commit_info: BlockInfo { epoch: 0, round: 0, id: HashValue(0000000000000000000000000000000000000000000000000000000000000000), executed_state_id: HashValue(744b32fe107b1fad72c320face854369851408d512e9ee11c019f965de8ec54b), version: 0, timestamp_usecs: 0, next_epoch_state: Some(EpochState { epoch: 1, verifier: ValidatorVerifier { address_to_validator_info: {5942d356f114089d4a46f2f3b0b15b52: ValidatorConsensusInfo { public_key: Ed25519PublicKey(7e3c4c48f406240433b116ee1566d19570b4e2a65d8a4264a1f1835715392ca2), voting_power: 1 }}, quorum_voting_power: 1, total_voting_power: 1 } }) }, consensus_data_hash: HashValue(0000000000000000000000000000000000000000000000000000000000000000) }, signatures: {} }), waypoint Waypoint { version: 0, value: HashValue(640ecacfd2447c0b4a44f0bcf596585cf0dec3c2a6ca77b73f5f98e80fbb0d08) }
INFO 2020-06-29 02:24:21 execution/executor/src/db_bootstrapper.rs:69 Genesis commited.
INFO 2020-06-29 02:24:21 libra-node/src/main_node.rs:158 network setup: role: validator, seed_peers: {5942d356f114089d4a46f2f3b0b15b52: [/ip4/0.0.0.0/tcp/58003/ln-noise-ik/bc9e1e478585fa19da7e09de7031d1836357969f9807f58c954a4b8c84ed9a77/ln-handshake/0]}, trusted_peers: {}
INFO 2020-06-29 02:24:21 network/src/connectivity_manager/mod.rs:161 ConnectivityManager: 0 seed peers
INFO 2020-06-29 02:24:21 network/simple-onchain-discovery/src/lib.rs:136 Update validator Network about new Node IDs
INFO 2020-06-29 02:24:21 consensus/src/consensusdb/mod.rs:39 Opened ConsensusDB at "/tmp/424eae01f12445fbab8b042705ac4daf/0/libradb/db/consensusdb" in 113 ms
INFO 2020-06-29 02:24:21 consensus/src/persistent_liveness_storage.rs:319 Start consensus recovery.
INFO 2020-06-29 02:24:21 consensus/src/persistent_liveness_storage.rs:335 The following blocks were restored from ConsensusDB :
INFO 2020-06-29 02:24:21 consensus/src/persistent_liveness_storage.rs:343 The following quorum certs were restored from ConsensusDB:
INFO 2020-06-29 02:24:21 consensus/src/persistent_liveness_storage.rs:81 The last committed block id as recorded in storage: LedgerInfo: [commit_info: BlockInfo: [epoch: 0, round: 0, id: 00000000, executed_state_id: 744b32fe, version: 0, timestamp (us): 0, next_epoch_state: EpochState [epoch: 1, validator: ValidatorSet: [5942d356: 1, ]]]]
INFO 2020-06-29 02:24:21 consensus/src/persistent_liveness_storage.rs:121 Consensus root block is [id: fd2a36ce, epoch: 1, round: 00, parent_id: 00000000]
```