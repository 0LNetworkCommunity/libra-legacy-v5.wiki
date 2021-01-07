1. Pull the branch v4.2.2
2. Build the project
3. make daemon
4. tail -f ~/logs/node.log | grep -e upgrade -e publish : you will see 'checking upgrade' once per epoch


In a new terminal:

To access cli: screen -rd cli

### Screen cli
make client 

In the client:

1. Derive the key pairs:
a r /root/libra/fixtures/mnemonic/carol.mnem
2. q b <#0 address>


In the node screen:

`git fetch && git checkout v4.2.3-rc.1 --force`

HEAD is now at d6a0eb9bc cli tool to create autopay instruction

Upgrade the libra node

`cargo build -p libra-node --release && sudo cp -f ~/libra/target/release/libra-node /usr/local/bin/libra-node`

`make daemon`


### Screen cli

Quit the client to ensure the latest version is loaded.

`make client`

Recover the keys
a r /root/libra/fixtures/mnemonic/carol.mnem

### Command Line 1: 
tail -f ~/logs/node.log | grep -e upgrade -e publish : you will see 'checking upgrade' once per epoch

### Screen Node:
`cargo run --release -p stdlib -- --create-upgrade-payload`

Check if the latest file is created: `ls -l language/stdlib/staged/stdlib.mv`

### Screen cli

`oracle upgrade <0th address>  /root/libra/ language/stdlib/staged/stdlib.mv`
