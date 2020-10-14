## Prepare a debug net from fixtures.

Fixtures are here: [Makefile](https://github.com/OLSF/libra/blob/OLv3/util/Makefile)

Start a debug net with fixtures from alice, bob, carol, dave, with fixtures in `../util/Makefile`
```
alice = 142.93.191.147
bob = 167.71.84.248
carol = 104.131.56.224
dave = 104.131.32.62
```

The ../utils/Makefile, automates this process.
1. Checkout `git pull && git checkout onboarding`
1. `cd libra/util/ && make compile register` (on each node)
When complete:
2. `cd libra/util/ && make genesis daemon` (on each node).

The network will start.

## onboard tx for Eve

Eve will be the new validator.
There is a fixture called ../fixtures/val_init.json which uses the same test data as in the Makefile for Eve.

From the `alice` machine, submit a miner onboarding transaction with

```
cd ~/node_data
miner onboard --file ~/libra/fixtures/val_init.json
```

Check that Eve has a balance of 0, by connecting a client. 
```
cd libra/util/
make client

libra% ol ms e9fbaf07795acc2e675961eb7649acdf
```

## Start Eve's node
NOTE: It's not clear if Eve can cannot a node, unless the configuration is submitted correctly. It's also not clear what the node.configs.toml needs to be for EVE.

Eve did not participate in genesis. She will not "register" with the same flow as the others. But the node state and keys needs to be initialized.
```
eve = 134.122.115.12
```

```
cd libra/util/
make init keys genesis daemon
```

