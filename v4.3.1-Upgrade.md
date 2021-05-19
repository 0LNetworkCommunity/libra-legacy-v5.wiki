# v4.3.1

Changes to Move `stdlib`:

- Autopay V2, more instruction types and reliability of transactions

Changes to 0L tooling:

- `txs`: Improved stability of account creation, added autopay types

- `ol`: stability subcommands `pilot`, `health`, and `start`



### Compatibility
Breaking changes to `0L.toml` file, which contains configurations for all 0L tooling, has changes which include new fields, and renamed fields. 

### What happens next:

- build binaries
- restart services to use new binaries

# Checkout and Build v4.3.1

```
# checkout

> git fetch && git checkout release-v4.3.1 -f && git pull

# build

> make bins install
```

# Migrate 0L.toml

The 0L.toml file has renamed fields. These will need to be updated before 0L tools work (miner, txs, and ol).

```
# If your 0L.toml is in the default location HOME/.0L/0L.toml

> ol init --fix

# if it is elsewhere

> ol init --fix --path <path/to/toml>

```

# Submit STDLIB upgrade vote.

build stdlib binaries and check the hash equals `863f424b5880e4799bbbc29e0b3f9202e71c1afead7934b56b1ef8a8e037f48c`
```
> make stdlib

Creating staged/stdlib.mv for upgrade oracle ... (took 1.633s)
sha256sum language/stdlib/staged/stdlib.mv
863f424b5880e4799bbbc29e0b3f9202e71c1afead7934b56b1ef8a8e037f48c  language/stdlib/staged/stdlib.mv

```

Send the transaction:

```
> txs oracle-upgrade

```

You can continue to configure the node while the STDLIB election is running.

# Fetch web-monitor files

v4.3.1 includes a web monitor. The html/js bundles need to be in `~/.0L/web-monitor/`. Use this `make` command to fetch them.

```
> make web-files
```

# Migrate Account.json

From v4.3.1 the new account.json includes an autopay_batch.json file in ~/.0L/

Validators with previous configurations will not have this file, and may impact the ability to use the file in the future.

NOTE: You must place your autopay_batch.json in the node home BEFORE this process.


Migrate with:

```
# copy previous autopay file or the one from https://github.com/LOL-LLC/donations-record/blob/main/clean.autopay_batch.json

> cp <autopay location> ~/.0L/autopay_batch.json


# migrate

> onboard fix
```

This will also create a backup of the autopay file using previous semantics of pre 4.3.1, at `~/.0L/back.autopay_batch.json`

# Restart your services

## libra-node:
```
# If using systemd daemon
> make stop
> make daemon

# If running in foreground (e.g. with tmux), first stop libra-node

> libra-node --config ~/.0L/validator.node.yaml

```
## miner:

`--is-operator` is a flag for a new feature, allowing mining to be done with operator keys signing txs (instead of owner key, which required mnemonic).


```
# enter `tmux`

> tmux a

# start miner

> miner --is-operator start 
```

## start web monitor

Make sure your port `3030` is open to the public. `-c` makes health checks run continuously.

```
> ol serve -c
```