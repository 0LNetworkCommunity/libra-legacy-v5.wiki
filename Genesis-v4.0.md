
## 0. Generate Github Token

NOTE: Check if you already have one from previous testnet genesis in `~/node_data/github.txt`

https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token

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

## 2. Generate new account and keys, Miner

You will have new accounts and keys. * Do not reuse previous mnemonic *
This step will generate keys, and a miner.toml config file in `~/.0L/miner/`

```
miner keygen
```

## 3. IMMEDIATELY SAVE YOUR MNEMONIC TO A PASSWORD MANAGER

## 4. Complete your miner profile

Add IP address of the miner
chain_id: must be "7:experimental"

```
~/.0L/miner/miner.toml
```

## 5. Mine your genesis block

This will mine your block_0.json, the proof of work. 
```
cd <project root>
miner genesis
```

## 6. Register for genesis
 
```
make register
```
- Troubleshooting: 
-- You need to have a github.txt with a github token in your `~/.0L/node` path