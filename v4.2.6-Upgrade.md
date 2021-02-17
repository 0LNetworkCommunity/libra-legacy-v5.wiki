### Summary steps

v4.2.6 is a patch to the STDLIB only, the libra-node does not change.

- checkout v4.2.6
- compile stdlib for upgrade
- check the sha256sum
- submit oracle upgrade tx

# Stdlib Hot Upgrade

## checkout v4.2.6

```
git fetch && git checkout v4.2.6 -f
``` 

## compile stdlib for upgrade

```
make stdlib
```

##### Alternative to Make command:

`cargo run --release -p stdlib`

Then:

`cargo run --release -p stdlib -- --create-upgrade-payload`

## Check sha256

The command above will output the sha256 hash.
The hash should equal:
`4f8fa83075a588b7cd72ef01881f4b804f6f4e5dd3fde6df4e6032f7a3449d02`

##### Alternative to Make command:
`sha256sum language/stdlib/staged/stdlib.mv`

## Connect a client

``` 
make client
```

##### Alternative to Make command:

Get a waypoint from ~/.0L/key_store.json then:

`cargo run -p cli -- -u http://localhost:8080 --waypoint <WAYPOINT> --chain-id 1`

## Submit tx

libra% `oracle upgrade 0 /root/libra/language/stdlib/staged/stdlib.mv`

NOTE: NEED THE FULL ABSOLUTE PATH


# Troubleshooting

### VM Validation error: SEQUENCE_NUMBER_TOO_OLD"

Solution: Resend the command.

Why: This happens because your miner app has been running and sending txs in another process, and the interactive client is unaware of the sequence number.