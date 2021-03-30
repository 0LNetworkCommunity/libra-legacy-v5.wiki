
v4.2.8 includes changes to stdlib, which require a hot upgrade.
No changes to libra-node
Changes to miner (allow using operator keys to sign)
New tools: TXS (transaction sender), and ol-cli (for monitoring and management).


### Summary steps

- update dev environment with `lld` OS dependency
- checkout v4.2.8
- compile Move stdlib for upgrade
- submit transaction


## Install `lld`

Ubuntu instructions.
lld is a linker service for c compiles. The 0L dev environment now depends on it, to achieve 2-4x faster compile times.

`sudo apt install -y lld`


## checkout v4.2.8

`git fetch && git checkout v4.2.8-rc.0 -f` 

## Build all binaries

`make bins`

## Build stdlib

`make stdlib`


##### Alternative to Make command:


```
# First build the Move libs
cargo run --release -p stdlib

# Then you must also, package them as a payload

cargo run --release -p stdlib -- --create-upgrade-payload
```

## Check sha256

The command above will output the sha256 hash.

The hash should equal:

`TBD`

##### Alternative to Make command:
`sha256sum language/stdlib/staged/stdlib.mv`

## Submit the upgrade transaction

### using TXS app

##### First initialize the TXS app with: 

`txs init`

Now inspect the ~/.0L/txs.toml to check if all paths are pointing to the correct files. If your source and home paths are different than defaults, edit them. 

##### Next, submit the upgrade transaction. By default this will use `HOME/libra/language/stdlib/staged/stdlib.mv`

`txs oracle-upgrade`

Note: If your source `stdlib` to a different path than the above, and/or you haven't updated `txs.toml` configs you can also be explicit about the file:

`txs oracle-upgrade -f <stdlib.mv file path>`


## Restart your node

```
make daemon
```

### Stop and Restart your miner

```
CTRL+C (to stop miner)
miner start
```