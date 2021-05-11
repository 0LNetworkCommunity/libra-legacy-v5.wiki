
# Easy Mode

There are a lot of things to configure to set up an 0L validator. Easy mode, makes some assumptions. 

You can optionally do [Hard Mode](https://github.com/OLSF/libra/wiki/Validator-Onboarding-Guide:-Hard-Mode), and build from source, and write your own config files.

This assumes your host is running Ubuntu (targeting 20.4).

## Install binaries

```
curl -sL https://raw.githubusercontent.com/OLSF/libra/main/ol/util/install.sh | sudo bash
```

## Make config files

#### Make new keys, and address:

```
onboard keygen
```
STOP. PLEASE WRITE THIS INFO DOWN *ON PEN AND PAPER*  NOW.

#### Create config files

Preferably use a template from url (usually on another node on the network). Something like: 

```
onboard val -u [their-ip-address]:3030
```

## Start 0L services

For the next step, you will run an app within `tmux`, a terminal multiplexer, to keep it running in background.

The `start` subcommand will run `pilot` app which continuously checks node and miner state and changes nodes. 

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
