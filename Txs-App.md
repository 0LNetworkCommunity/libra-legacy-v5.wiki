
## App Logic

- Get all tx params from toml file or hardcoded `struct Profile::default()` - by default
- If there is -s 

### Step-1: Local swarm
```
// Get tx params from local swarm - some params hard coded in source code
cargo r -p txs -- -s ~/libra/swarm_temp create-account -a ~/account.json  
```
- If we have -s flag, get `url` and `waypoint` tx params from local swarm and all others from hardcoded in source code.

### Step-2: `txs.toml` or `struct Profile::default()`

```
// Get tx params from txs.toml (e.g. ~/.0L/txs.toml) or use `struct Profile::default()`
cargo r -p txs -- create-account -a ~/account.json   
```
- Otherwise, get all tx params from toml file or hardcoded `struct Profile::default()`, except `auth_key`, `address`, `keypair` which are derived from mnemonic which is entered by user/std-in.

### Step-3: Command line

- Get `url` and/or `waypoint` from command line, and override Case-1 and Case-2.  
  (Note: If we accept this, we do not need `submit_tx.rs :: get_tx_params_from_command_line()` anymore, do we?)

```
// Get/override some tx params from command line
cargo r -p txs -- -u "http://localhost:39513/" -w "0:5e65aa4ccfba16ed167f87f7dff8846b7eda315af90f88ac15d889758a744dda" create-account -a ~/account.json 
```

### Step-4: Dynamic waypoint from `key_store.json`

- If there is `key_store.json`, get/override `waypoint`.
- e.g. `~/.0L/key_store.json`  






 

https://github.com/OLSF/libra/blob/tx-sender/txs/src/submit_tx.rs#L26
``` Rust
/// All the parameters needed for a client transaction.
pub struct TxParams {
    /// User's 0L authkey used in mining.
    pub auth_key: AuthenticationKey,
    /// User's 0L account used in mining
    pub address: AccountAddress,
    /// Url
    pub url: Url,
    /// waypoint
    pub waypoint: Waypoint,
    /// KeyPair
    pub keypair: KeyPair<Ed25519PrivateKey, Ed25519PublicKey>,
    /// User's Maximum gas_units willing to run. Different than coin. 
    pub max_gas_unit_for_tx: u64,
    /// User's GAS Coin price to submit transaction.
    pub coin_price_per_unit: u64,
    /// User's transaction timeout.
    pub user_tx_timeout: u64, // for compatibility with UTC's timestamp.
}
```



## Implemented Commands:

```
txs ... create-account -a /opt/account.json
txs ... oracle-upgrade -u /libra/fixtures/upgrade_payload/foo_stdlib.mv
```

## Usage

Example usage for `create-account` sub-cmd:
```
// Get tx params from txs.toml (default) - e.g. ~/.0L/txs.toml
cargo r -p txs -- create-account -a ~/account.json                                    

// Get tx params from local swarm - some params hard coded in source code
cargo r -p txs -- -s ~/libra/swarm_temp create-account -a ~/account.json  

// Get/override some tx params from command line
cargo r -p txs -- -u "http://localhost:39513/" -w "0:5e65aa4ccfba16ed167f87f7dff8846b7eda315af90f88ac15d889758a744dda" create-account -a ~/account.json 

/// Also useful:
// Show txs flags
cargo r -p txs foo  // todo: this is a workaround, what is the correct way?

// Help <subcommand>
cargo r -p txs -- help create-account
## Get Tx Params Logic
```
- If there is swarm path 
