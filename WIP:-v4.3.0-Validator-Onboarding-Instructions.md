
# Easy Mode

There are a lot of things to configure to set up an 0L validator. You can optionally do Hard Mode, and build from source, and write your own config files. Or use pre build binaries and templates.

This assumes your host is running Ubuntu (targeting 20.4).

## Install binaries

```
curl -sL https://raw.githubusercontent.com/OLSF/libra/util/install.sh | bash
```

## Make config files

#### First make new keys:

```
onboard keygen
```

#### Create the files

Use a template from url (usually on another node on the network). Something like: 

```
onboard val -u [their-ip-address]:3030
```

## Start 0L services

The `start` subcommand will run `pilot` app which continuously checks node and miner state and changes nodes. Run this in a `tmux` or `screen` instance.

```
# or `tmux a` to reattach to a previous session
tmux 

ol start

# press <ctrl+b> then <d> to detach from tmux without stopping the app. Reattach with `tmux a`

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
