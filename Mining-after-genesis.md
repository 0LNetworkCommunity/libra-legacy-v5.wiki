# Resume mining

These instructions are to run the 0L `miner` app. This creates VDF proof of work, and submits to the chain sequentially.

Warning: There is a bug in v3.0.13, that requires you to start the miner a second time after the block_1 is created, more below.

## Start a `screen` instance

Make `screen` work for backgrounding and resuming sessions:
```
screen -S miner
```
note: you may want to use separated `screen` instances for different purposes like `screen -S node` for doing node configuration.

## Confirm the files

you should have 
- node_data/blocks/block_0.json
- node_data/miner.toml

## Resume the miner
The miner will resume mining. The first block to be created is block_1.json (which takes as the preimage input the sha256 hash of block_0.json)

You can run:
```
# go to the directory that encloses your /blocks/ path
cd ~/node_data/
export NODE_ENV=prod
miner start
```

## Check mining state

After a block gets submitted (or after a crash in case of block_1), you can from another terminal or screen instance connect to the network and query for state. Use these directions to connect a libra client and execute: `ol miner_state <account>`.
https://github.com/OLSF/libra/wiki/Connect-a-client-to-network

## Using `screen`
IMPORTANT: if you would like to exit the `screen` but keep the miner working, (miner to run in the background) you must "unhook" your terminal from the screen instance.
unhook the terminal with key strokes:
`ctrl+a, ctrl+d`.

This will take you back to the terminal from before your entered `screen`.

To return to screen and the background miner tasks, you can reattach to the screen with 
```
screen -r miner
```

## Bug in 3.0.13

The first block mined and submitted (block_1.json) will cause the miner to crash. Most likely the block was submitted successfully, but the miner crashed while waiting for the response. After the crash you can resume mining with the instructions above, and subsequent blocks will continue to be produced and submitted successfully.


### Common issues with screen:

If you ran screen multiple times with the same socket name `ol` you might find there are multiple `screen` instances running, and you may not know which has the `miner` instance you are expecting. You may prefer to stop all instances, and then create a new one, and start mining again.
```
# see the screen processes running
screen ls
# kill all the processes
killall screen

# you can resume instructions above.

```