
This is a minor upgrade due to changes in stdlib, some which break apis, see semantics: https://github.com/OLSF/libra/wiki/Versioning-Semantics

As such Part 1 will be the voting and upgrading of stdlib. And Part 2 will be upgrading tooling.

These steps are only for CURRENT validators of the validator set.

## Includes

* changes to stdlib, which require a hot upgrade.

* no changes to libra-node. Libra node 4.2.8 is compatible with stdlib 4.3.0, while a transition occurs.

* cli tool changes: `onboard` is separate from `miner`, replacing `miner val-wizard`.

* web-monitor: serves node and network status on :3030


### What happens next:

Do this from the machine which you will be building the Move `stdlib`, and voting (which may be your node, but also optionally your local workstation). You will need to enter a mnemonic for the upgrade vote.

- compile the OL Move stdlib.
- Submit the compiled file to network, thus "voting" for that upgrade.

# Checkout and Build v4.3.0

```
# checkout

> git fetch && git checkout v4.3.0 -f

```

NOTE: You will NOT build the binaries during Part 1, to prevent incompatibility until the `stdlib` is actually upgraded.

# Build stdlib

```
# simply run:

> make stdlib

# output

Creating staged/stdlib.mv for upgrade oracle ... (took 1.259s)                           
sha256sum language/stdlib/staged/stdlib.mv                                           
82fef8f77a2c046e40e17c857608f318a7db5fd64af6ca044a2e105bf82c6e25  language/stdlib/staged/stdlib.mv
```

### Check the sha256 for stdlib.mv

The command above will output the sha256 hash.

The hash should equal:

`82fef8f77a2c046e40e17c857608f318a7db5fd64af6ca044a2e105bf82c6e25


###### Alternative to `make stdlib` command:


```
# First build the Move libs

> cargo run --release -p stdlib

# Then you MUST also package it as a payload

> cargo run --release -p stdlib -- --create-upgrade-payload

# check hash
> sha256sum language/stdlib/staged/stdlib.mv
```

### Submit the upgrade transaction

```
# using `txs` app:

> txs oracle-upgrade

```