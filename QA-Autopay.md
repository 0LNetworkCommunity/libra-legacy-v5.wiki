Recover the account of node 0:

When logging into CLI, use the mnemonics in libra/fixtures/mnemonic/

e.g. "alice": "talent sunset lizard pill fame nuclear spy noodle basket okay critic grow sleep legend hurry pitch blanket clerk impose rough degree sock insane purse"

Create a new user `eve`:

`a cu 0 /root/libra/fixtures/eve_init_stage.json`


Enable Autopay on `alice`:

`a ae 0`


Set autopay instruction, `alice` pays `eve`:

`a ca 0 1 3dc18d1cf61faac6ac70e3a63f062e4b 10 10`

Query balances:
```
q b 4c613c2f4b1e67ca8d98a542ee3f59f5
> Balance is: 67.562705GAS

q b 3dc18d1cf61faac6ac70e3a63f062e4b
> Balance is: 0.000000GAS
```