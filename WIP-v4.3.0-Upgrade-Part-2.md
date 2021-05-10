# Part 2 - Node upgrade

### Compatibility
the 0L.toml file, which contains configurations for all 0L tooling, has changes which include new fields, and renamed fields. 

### What happens next:

- build binaries
- restart services to use new binaries

# Checkout and Build v4.3.0

```
# checkout

> git fetch && git checkout release-v4.3.0 -f

# build

> make bins install
```

# Migrate 0L.toml

The 0L.toml file has renamed fields. These will need to be updated before 0L tools work (miner, txs, ol-cli).

```
# If your 0L.toml is in the default location HOME/.0L/0L.toml
ol init --fix

# if it is elswhere
ol init --fix --path <path/to/toml>

```
# Fetch web-monitor files

```
make web-files

```


# Restart your services

```
# node:

make daemon

# miner:
# enter `screen` or `tmux`
# CTRL+C (to stop miner)

# start miner
# --is-operator is a new feature, allowing mining to be done with operator keys signing txs (instead of owner key, which required mnemonic).
miner --is-operator start 
```