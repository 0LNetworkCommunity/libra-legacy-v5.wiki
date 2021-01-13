Recover the account of node 0:

When logging into CLI, use the mnemonics in libra/fixtures/mnemonic/

e.g. alice: "talent sunset lizard pill fame nuclear spy noodle basket okay critic grow sleep legend hurry pitch blanket clerk impose rough degree sock insane purse"

Create a new user `eve`:

`account create_user 0 /root/libra/fixtures/eve_init_stage.json`


Enable Autopay on `alice`:
`autopay_enable | ae <sending_account>`
`account autopay_enable 0`


Set autopay instruction, `alice` pays `eve` 10% of her balance until epoch 55:

`autopay_instruction | ai <sending_account> <instruction_id> <payee_account> <end_epoch> <percent_integer>`

`account autopay_instruction 0 1 3dc18d1cf61faac6ac70e3a63f062e4b 55 10`

Query balances:
```
//alice
query balance 4c613c2f4b1e67ca8d98a542ee3f59f5
> Balance is: 67.562705GAS

//eve
query balance 3dc18d1cf61faac6ac70e3a63f062e4b
> Balance is: 0.000000GAS
```