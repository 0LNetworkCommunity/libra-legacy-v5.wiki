### Summary steps

v4.2.6 is a patch to the STDLIB only, the libra-node does not change.

- checkout v4.2.6
- compile stdlib for upgrade
- check the sha256sum
- submit oracle upgrade tx


## checkout v4.2.6

`git fetch && git checkout v4.2.6 -f`

# Stdlib Hot Upgrade

## compile stdlib for upgrade

Using Makefile:
`make stdlib`

#### Alternative to Make command:

`cargo run --release -p stdlib`

Then:

`cargo run --release -p stdlib -- --create-upgrade-payload`

## Check sha256

The command above will output the sha256 hash.
The hash should equal:
`f08d27bbc56437412e193af15ba1970d6bb8d0c6fe0b4e1ad78d46654e252437`

### Alternative to Make command:
`sha256sum language/stdlib/staged/stdlib.mv`

## Submit tx

connect a client

`make client`

submit tx

libra% `oracle upgrade 0 /root/libra/language/stdlib/staged/stdlib.mv`

NOTE: NEED THE FULL ABSOLUTE PATH

#### Alternative to Make command:

Get a waypoint from ~/.0L/key_store.json then:

`cargo run -p cli -- -u http://localhost:8080 --waypoint <WAYPOINT> --chain-id 1`