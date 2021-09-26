# Hard Mode

You are here because you build your own binaries, set config files in the right places, and have `vi` muscle memory.

If you took a wrong turn you may be looking for: [Easy Mode](https://github.com/OLSF/libra/wiki/Validator-Onboarding-Guide:-Easy-Mode).


# Things you will need:

- A unix host machine, e.g Linux Ubuntu 20.4.

Settings for the host:
- You need to set a *static* IP address for that host.
- You need to open ports 6179, 6180, 8080, 3030 on the host


6179, 6180 should be open to all, it's for consensus and uses noise encryption. 

3030 is for your web dashboard, so could just be your home ip if it's fixed.

8080 is for json RPC, you may not need this unless you want to send tx from a client to that node.


## 1. Set up a host
These instructions target Ubuntu.

1.1. Set up an Ubuntu system  to which you have `ssh` access in a cloud service. <br>
1.2. You'll want to use `screen` (or `tmux`) to persist the terminal session of the building. `screen -S build`, then you can rejoin the session with `screen -rd build`

1.3. Clone this repo: 

`git clone https://github.com/OLSF/libra.git`

1.4. Config dependencies: 


You likely need `sudo` for this.

Note: after `rust` and `cargo` get installed you are prompted to set a `PATH` environment variable. Follow those instructions or reset your terminal. 


```
# with sudo
sudo make deps

# follow cargo instructions or reset terminal
source ~/.bashrc
```

Alternatively: follow the steps in `ol/util/setup.sh` 

For more details: https://github.com/OLSF/libra/wiki/OS-Dependencies

1.5. Build the source and install binaries:

```
cd </path/to/libra/source/> 
make bins install
```

## 2. Generate Keys

(In-depth guide here: https://github.com/OLSF/libra/wiki/Account-creation-for-validators)

Before you start: have the static IP address of your node, and a fun personal statement to place in your first "delay proof".

2.1. Generate new keys and account: 

Run keygen as many times as you like, and choose a mnemonic. 


## 3. STOP. WRITE THIS INFO DOWN ON PEN AND PAPER. NOW.

Mnemonic and Address are not saved anywhere.

```
onboard keygen
```


## 4. Generate account files

Run the validator onboarding wizard, and answer questions: 

The `onboard` tool creates a number of files, necessary to create accounts on chain, configure the 0L tools, and set keys for consensus.

You can use onboard with a template from file, from url, or without template.

```
# using URL to fetch a template (most common)
onboard val -u http://<ip-address>:3030

# without template, note: assumes an autopay_batch.json is in the project root.
onboard val
```

The output of this file is an account.json, which has all configurations needed to create a validator account on chain. For convenience this is also served by the web-monitor, at `http://<your-ip>:3030/account`.

#### (Optional) Start the web-monitor:

`ol serve`

Check your account data here: `http://<your-ip>:3030/account`

#### Backup your files: 

`cp -r ~/.0L/* ~/.0L/init-backup/`


#### Onboard

Send the `~/.0L/account.json` or if your server is running `http://<your-ip>:3030/account` to someone that has GAS and can execute the account creation transaction for you.


The person onboarding you can follow these instructions (https://github.com/OLSF/libra/wiki/Create-an-account-on-chain)

## 3. Fast forward to the recent state 

Speed up the sync of ledger by restoring a backup. The following command will fetch the latest epoch archive, usually from within the last 24h.

```
ol restore
```

## 4 Start the node in `fullnode` mode:

4.1 Within your screen or tmux session, start the node.
Note: the instruction starts the node in the same process. If you detach your terminal it will stop. So do this in `screen` or `tmux`.

Note: temporarily: as of v4.2.8 you'll need to increate your host's file descriptors. Fix is in the works. For now:
```
# increase file descriptors
ulimit -n 200000
#start node 
libra-node --config /root/.0L/fullnode.node.yaml

```

4.2. Check your logs. `tail -f ~/.0L/logs/node.log`

When the sync is ongoing, you'd see something like this:

======================================  round is 17897\
======================================  round is 17898\
======================================  round is 17899

You might see some network errors due to drops, but should again see round numbers. 

This command will tell you the sync state of a RUNNING local node: `db-backup one-shot query node-state`

## 5. Start producing delay proofs ("delay mining")
Before you start: You will need your mnemonic, and to use `screen`.

5.1. Run the miner within its own `screen` session: `screen -S miner` (or connect to an existing one with `screen -rd miner`)
5.2. Start the miner `miner start`, enter your mnemonic.

## 6. Restart node in `validator` mode


Once the network is synced and sufficient mining has been done (20 proofs per epoch/day), you are eligible to enter validator set.

Once in the validator set, the node can connect to other validators and sign blocks.


6.1. On the next epoch, start node in `validator` mode.

Restarting and point to validator node. In a screen terminal, run the validator.

Again, there may be an issue with file descriptors, increase with `ulimit -n 100000` before starting node


```
# stop libra-node daemon
make stop
# and just in case, stop all processes
killall libra-node
# optionally increase file descriptors limit, temporary fix for v4.2.8
ulimit -n 100000
# then restart with
libra-node --config validator.node.yaml
```

6.2 Restart the miner after your validator is running, refer to [Step 5](https://github.com/OLSF/libra/wiki/Validator-Onboarding-Guide#5-start-producing-delay-proofs-delay-mining) - ctrl+ C and restart it. 