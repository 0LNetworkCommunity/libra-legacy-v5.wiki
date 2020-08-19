NOTE: This assumes you have done registration successfully, using **v3.0.10** and your binaries are compiled.

## Confirm node_data files

`node_data` will have all config files needed to run a libra-node, plus will be the home of libradb where all the state is stored.

After Registration was done you should have the following files in ~/node_data 

* miner.toml
* github_token.txt
* key_store.json
* blocks/block_0.json

## export NODE_ENV=prod
This is to doubly confirm your node will be running NODE_ENV= prod.
From any path `export NODE_ENV=prod` or add this to your bash profile:
`echo export NODE_ENV=prod >> ~/.bashrc` * or wherever your bash profile exists.

## Build genesis

```
git checkout v3.0.10
~/libra/util/
NODE_ENV=prod make genesis

```

## Start Node

This will copy a `systemd` file `libra-node.service` from ~/node_data/ to the linux system files. You must customize the libra-node.service to your needs. 

Note: There are two templates of libra-node.service in /libra/util. The standard template assumes you are running as root (which is not a secure option). Depending on your server set-up (username and home path) you should edit libra-node.service.not-root, editing for the correct username and paths.

```
~/libra/util/
make daemon

```

## resume mining
Make `screen` work for backgrounding and resuming sessions:
```
screen -S ol
```

Start the miner
```
cd ~/libra/util/
NODE_ENV=prod make miner
```
IMPORTANT: for miner to run in the background you must "unhook" your terminal from the screen instance. Other wise when you exit the terminal, the miner will stop.
unhook the terminal with key strokes:
`ctrl+a, ctrl+d`.

This will take you back to the terminal from before your entered `screen`.

To return to screen and the background miner tasks, you can reattach to the screen with 
```
screen -r
```

### Common issues with screen:

If you ran screen multiple times with the same socket name `ol` you might find there are multiple `screen` instances running, and you may not know which has the `miner` instance you are expecting. You may prefer to stop all instances, and then create a new one, and start mining again.
```
# see the screen processes running
screen ls
# kill all the processes
killall screen

# you can resume instructions above.

```