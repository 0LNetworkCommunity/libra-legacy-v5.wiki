
v4.2.8 includes changes to stdlib, which require a hot upgrade.
No changes to libra-node
Changes to miner (allow using operator keys to sign)
New tools: TXS (transaction sender), and ol-cli (for monitoring and management).


### Summary steps

- checkout v4.2.8
- compile Move stdlib for upgrade
- submit transaction

# Miner and CLI updates to onboard new validators

## checkout v4.2.8

```
git fetch && git checkout v4.2.8 -f
``` 

## compile stdlib

```
make stdlib
```

##### Alternative to Make command:

`cargo run --release -p stdlib`



## Restart your node

```
make daemon
```

### Stop and Restart your miner

```
CTRL+C (to stop miner)
miner start
```