# v4.3.2

Changes to Move `stdlib`:

- Patch onboarding workflow
-- Prospective validator should be added immediately to ValidatorUniverse
-- Create an `add` transaction for ValidatorUniverse, so that the user can add self as a validator candidate.
-- Patch `join` transaction for joining validator set. The is_jailed() check was limited to testnet.

Changes to Libra Node:
- JSON RPC includes a new method to return `Stats` structs. Statistics on the validator set.

Changes to `ol`
- update `ol start` to not restore database by default
- Web monitor: N=new data being served: Stats
- Web monitor: updates to js client

Changes to `onboard`
- set waypoints correctly on onboard

### Config Compatibility

No changes to 0L.toml, key_store.json, or node.yaml

Changes to web-monitor static files

### What happens next:

- build alls binaries (includes stdlib)
- submit vote for upgrade

# Checkout and Build v4.3.2

checkout:
```
git fetch && git checkout release-v4.3.2 -f && git pull
```

build (this includes Move stdlib):
```
make bins install
```

# Submit STDLIB upgrade vote.

build stdlib binaries and check the hash equals `863f424b5880e4799bbbc29e0b3f9202e71c1afead7934b56b1ef8a8e037f48c`

Build the binaries:
```
make stdlib
```

Output:
```
Creating staged/stdlib.mv for upgrade oracle ... (took 1.633s)
sha256sum language/stdlib/staged/stdlib.mv
863f424b5880e4799bbbc29e0b3f9202e71c1afead7934b56b1ef8a8e037f48c  language/stdlib/staged/stdlib.mv

```

Send the transaction:

```
> txs oracle-upgrade

```

# Update web-monitor files

```
> cp -r ol/cli/web-monitor/public/* ~/.0L/web-monitor
```

# Restart your services

`ol start is the preferred method for starting services
```
# start the pilot functionality
ol start

#  If not using `ol start`

## node:

> libra-node --config ~/.0L/validator.node.yaml

```
## miner:

Note: `--is-operator` is a recent feature, allowing mining to be done with operator keys signing txs (instead of owner key, which required mnemonic).


enter `tmux`
```
tmux a
```

start miner:

```
miner --is-operator start 
```

## start web monitor

Make sure your port `3030` is open to the public. `-c` makes health checks run continuously.

Start monitor, and keep running health checks:

```
ol serve -c
```