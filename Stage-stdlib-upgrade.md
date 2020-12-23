## Reproduce stdlib upgrade on devnet

### Log into devnet nodes
- alice
`root@142.93.191.147`

- bob
`root@167.71.84.248`

- carol
`root@104.131.56.224`

`screen -rd node`

### Mock mainnet
1. Checkout the mainnet version: 

`git checkout 4.2rc2 --force`

2. Start network with `make smoke` on each
- Let it run for 60 seconds (until next devnet epoch)

This will create enough state for a mock pre-upgrade mainnet.

3. Stop all nodes alice, bob, carol. (ctrl+c from `make smoke` screen).

### Upgrade 1: Stage the `libra-node` upgrade (Rust)

Now the validators will update the Rust code first, and run a new node.

1. Checkout user-role branch

3. restart the nodes, with old state

`make start`

### Upgrade 2: Stage the `stdlib` upgrade (Move)

1. Switch to screen with cli: screen -rd cli

2. Start a libra CLI

`Make client`
3. Recover Wallets on each alice, bob, carol

libra% `account recover <mnemonic file>`, or `a r <mnemonic file>`

- alice
  `a r /root/libra/fixtures/mnemonic/alice.mnem`

- bob
  `a r /root/libra/fixtures/mnemonic/bob.mnem`

- carol
  `a r /root/libra/fixtures/mnemonic/carol.mnem`


4. Send upgrade Transaction in CLI

libra% `oracle upgrade <sender account> <path to stdlib compile>`, or `o u <sender account> <path to stdlib compile>`

- alice

`o u 4c613c2f4b1e67ca8d98a542ee3f59f5 /root/libra/fixtures/upgrade_payload/foo_stdlib.mv`

- bob

`o u 88e74dfed34420f2ad8032148280a84b /root/libra/fixtures/upgrade_payload/foo_stdlib.mv`

- carol

`o u E660402D586AD220ED9BEFF47D662D54 /root/libra/fixtures/upgrade_payload/foo_stdlib.mv`

### Watch for upgrade

On Epoch 2 you should see

```

```

### Troubleshooting

If you get SEQUENCE_NUMBER_TOO_OLD, try sending tx again. It’s just that the client doesn’t have the current sequence number if miner is running in background.
