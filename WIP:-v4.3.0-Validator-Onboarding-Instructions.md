
# Easy Mode:
Assumes you are on Ubuntu 20.4, or Debian

### Install binaries

`curl -sL https://raw.githubusercontent.com/OLSF/libra/release-v4.3.0/util/install.sh | bash`

### Run Wizard

#### First make new keys: `wizard keygen`

#### Create files

You can do this with `wizard val`, which will prompt you for your mnemonic.

There are a lot of configs, you should optionally use a template broadcast by a node on the network. Something like: 

`wizard val -u <upstream-node-ip>:3030`

### Start Pilot

The `pilot` app will run continuously and switch your node and miner between modes as needed. It's experimental, be patient. 

### Have someone submit the account creation on chain.

Tell a friend to do: `txs create-validator -u <your-ip-address>:3030`
