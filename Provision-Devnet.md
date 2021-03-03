# Quick start

A OLSF devnet runs with the following nodes. If you have permissions connect with `shh root@ip-address`
```
alice = 157.230.15.42
bob = 167.71.84.248
carol = 104.131.56.224
```
On each devnet node:
1. Pull the target commit.
2. run `make smoke-reg` on each machine. Wait for each to complete.
4. run `make smoke-gen start` on each machine, and they will start a network.

# Summary

1. (optional) Setting up a dev genesis ceremony
2. Node configuration
3. Commands for devnet


# Devnet Genesis ceremony (optional)

This assumes there is a github repo which is dedicated to devnet. In the makefile the defaults are for github.com/OLSF/dev-genesis

The defaults use personas: alice, bob, carol whose configs and mnemonics can be found in `/fixtures/`

Optionally change the set layout with:
1. create a new set layout with the accounts of nodes participating in devnet, file: `util/set_layout_devnet.toml`
2. On any of the nodes run `make set-layout`.

# Node configuration

## 1. OS dependencies can be installed with libra/setup.sh. Devnet nodes usually are already configured, run this only if adding new nodes.

## 2. Set environment variables 

### TL;DR

`export NODE_ENV=test NS=alice TEST=y V=2.4.6`

### NODE_ENV
for `prod`, `stage` or `test`. 

`> export NODE_ENV=test` will use "easy" difficulty of vdf and stdlib testnet settings.

`> export NODE_ENV=stage` will use "hard" difficulty of vdf and stdlib stagingnet settings which is similar to prod, except accelerated epochs.
`> export NODE_ENV=prod` will use "hard" difficulty of vdf and the production stdlib (epochs take 24hrs, and account creation is rate limited).
3. Set the name of the persona on each machine, with the NS (namespace) env variable.

### NS, namespace

`> export NS=alice`

### TEST, is test

4. Set if this is a test network

`> export TEST=y`

### V, version

5. Set the git branch/tag/version you are testing

`>export V=v2.4.6`

## Check env variables

use `make check` and inspect if the env variables are correct.

Note: if some fields are missing `make fixtures` can copy files to correct locations. Only needed for debugging as this command is already run with `smoke-reg` below.


# Make commands

### TL;DR
Start Devnet
`make devnet-pull devnet`

Preferably run these commands in a `screen`, such as `screen -S node`, and connect with `screen -rd node`

### Default devnet from fixtures

Assumes three nodes in ceremony (Alice, Bob, Carol), plus one which will be onboarded (Eve)

0. pull code

`make devnet-pull` will pull code according to `V`

1. Start each node from genesis fixtures

`make devnet`

### Reset defaults

If something is wrong with the genesis ceremony repository (github.com/OLSF/dev-genesis) then the ceremony needs to be rerun (instead of using the fixtures).

0. Run ceremony on all nodes:
`make devnet-reset`


# Mining

To start a miner, you'll need to exit `screen`, and start a new one. (ctrl+a then ctrl+d to exit without disconnecting screen)
1. Start a new screen with `screen -S miner` or reconnect to existing with `screen -rd miner`
2. execute the miner app `cargo run -p miner -- start`
3. Enter the mnemonic for the persona of that node. Can be found for example in `/fixtures/mnemonic/alice.mnem`
