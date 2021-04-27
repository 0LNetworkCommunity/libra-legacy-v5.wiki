
# Easy Mode:
Assumes you are on Ubuntu 20.4, or Debian

## Install binaries

```
curl -sL https://raw.githubusercontent.com/OLSF/libra/release-v4.3.0/util/install.sh | bash
```

## Make config files

#### First make new keys:

```
onboard keygen
```

#### Create the files

You can do this with `onboard val`, which will prompt you for your mnemonic.

There are a lot of configs, you should optionally use a template broadcast by another node on the network. Something like: 

```
onboard val -u [their-ip-address]:3030
```

## Start pilot app

The `pilot` app will run continuously and switch your node and miner between modes as needed. Run this in a `tmux` or `screen` instance

```
tmux 
// or `tmux a` to reattach to a previous session

ol pilot

// press <ctrl+b> then <d> to detach from tmux without stopping the app. Reattach with `tmux a`

```

#### Check the web monitor

Go to: http://[your-ip-address]:3030

You can also view your configs at [your-ip-address]:3030/account.

These will be the configs that create the account.

## Have someone submit the account creation on chain

Tell a friend to do:
```

txs create-validator -u [your-ip-address]:3030

```
