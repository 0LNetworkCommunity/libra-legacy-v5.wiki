# What happens next:

- build all binaries (includes stdlib)
- submit vote for upgrade

# Release notes

Changes to Move `stdlib`:


### Config Compatibility

No changes to 0L.toml, key_store.json, or node.yaml

Changes to web-monitor static files


# Checkout and Build v4.3.2

checkout:
```
git fetch && git checkout release-v4.3.2 -f && git pull
```

build (this includes Move stdlib):
```
make bins install
```

# Submit upgrade vote.


The step above also built stdlib and created the upgrade bundle.

You can check the hash with:

```
sha256sum language/stdlib/staged/stdlib.mv
```

v4.3.2 hash is: `761ba4bad87773d7eae4e2ded2978359f631c37794054b0ea671cc5c481d1f90`


Send the transaction:

```
txs oracle-upgrade
```

# Update web-monitor files

```
# if web folder does not exist
mkdir ~/.0L/web-monitor
cp -r ol/cli/web-monitor/public/* ~/.0L/web-monitor
```

# Restart your services

`ol start` is the preferred method for orchestrating services

start the pilot mode:
```
ol start
```

#  If not using pilot mode:

## node:
```
libra-node --config ~/.0L/validator.node.yaml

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

## monitor:

Make sure your port `3030` is open to the public. `-c` makes health checks run continuously.

Start monitor, and keep running health checks:

```
ol serve -c
```