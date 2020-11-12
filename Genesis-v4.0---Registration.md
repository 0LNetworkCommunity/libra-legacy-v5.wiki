Have these things ready:
- A github token
- A fun statement
- The IP address of your node.

Assuming you have a github token, and the binaries installed, you should be able to complete registration with three steps:
```
#creates new keys, and initializes a miner.toml file
miner keygen
#creates your proof of work
miner genesis
#registers your data to a shared github repo
make register 
```

## 0. Generate Github Token

NOTE: Check if you already have one from previous testnet genesis in `~/node_data/github.txt`

https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token

```
mkdir ~/.0L/node
cat <github token> > ~/.0L/node
```

## 1.  Build project

If you have an existing version of the Libra service running, make sure to stop it:
```
sudo service libra-node stop
```

Install all dependencies and compile in one step, with the Makefile helper.

```
cd <project root>
git checkout v4.0
make install
```
Or to DIY:
```
<instructions>
```

#### Troubleshooting
* You may encounter errors related to Rust, version should be 1.4.6
* You may encounter errors related to memory running out.
* Dependencies such as jq and rq are platform specific. The makefile targets Ubuntu.

## 2. Generate new account and keys

You will have new accounts and keys. * Do not reuse previous mnemonic *
This step will generate keys, and a miner.toml config file in `~/.0L/miner/`

```
miner keygen
```
IMMEDIATELY SAVE YOUR MNEMONIC TO A PASSWORD MANAGER


## 3. Mine your genesis block
Check all your data in miner.toml is correct with `make check`. Otherwise edit it in `$HOME/.0L/miner.toml`

This will mine your block_0.json, the proof of work. 
```
cd <project root>
miner genesis
```

#### Troubleshooting
Check your miner profile
```
cat ~/.0L/miner/miner.toml
```


## 4. Register for genesis

 
```
make register
```

Check your data at github.com/0LSF/experimental-genesis

- Troubleshooting: 
-- You need to have a github.txt with a github token in your `~/.0L/node` path
