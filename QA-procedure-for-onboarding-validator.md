## Prepare a debug net from fixtures.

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

## onboard workflow for Eve

Eve will be the new validator.
There is a fixture called ../fixtures/val_init.json which uses the same test data as in the Makefile for Eve.

From the `alice` machine, submit a miner onboarding transaction with

`miner onboard --file ../fixtures/val_init.json`
