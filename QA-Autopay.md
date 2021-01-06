Recover the account of node 0:

`a r /root/libra/fixtures/mnemonic/alice.mnem`

Create a new user `eve`:

`a cu 4c613c2f4b1e67ca8d98a542ee3f59f5 /root/libra/fixtures/eve_init_stage.json`


Enable Autopay on `alice`:

`a ae 4c613c2f4b1e67ca8d98a542ee3f59f5`


Set autopay instruction, `alice` pays `eve`:

`a ca 4c613c2f4b1e67ca8d98a542ee3f59f5 1 3dc18d1cf61faac6ac70e3a63f062e4b 10 10`

Query balances:
```
q b 4c613c2f4b1e67ca8d98a542ee3f59f5
> Balance is: 67.562705GAS

q b 3dc18d1cf61faac6ac70e3a63f062e4b
> Balance is: 0.000000GAS
```