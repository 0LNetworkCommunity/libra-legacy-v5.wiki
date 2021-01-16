## Onboarding
Libra is an account based system. Similar to Ethereum no onchain state exists until a transaction creates the onchain state, meaning another user must send a transaction for a new user being onboarded.

0L has some safety guarantees for rate-limiting against DOS for end-user creation (and additional rate limits against changes to validator lists). 

### Prospective End Users
A prospective end user (Bob) creates an account using the `miner` tool. A manifest file will be created called "account.json" which will be used for onboarding. The miner will first produce a VDF proof ("block") targeting 10mins on XXX CPUs. 


### Prospective Validators
Prospective validators have additional configurations required onchain, some of which are potentially disruptive validator security (validator universe, validator configs, validator set inclusion). They have a separate wizard in the miner tool.

### Workflow

#### Bob
1. Bob runs account creation wizard

Create a new key/menmonic, produce a vdf proof, and write /.0L/blocks/block_0.json and account.json manifest

```
#creates account.json in the current directory `./`
cargo run -p miner -- create

#save to a different path
cargo run -p miner -- create --path my/account/path/

```

NOTE: for testing purposes, you may not want to wait 10mins for a proof. `NODE_ENV=test` creates proofs of 1 second in length.
```
NODE_ENV=test cargo run -p miner -- create --path my/account/path/
```

For validators add `--validator`

```
#creates a validator account.json (in current path)
cargo run -p miner -- create --validator
```

### Already ran keygen and have a mnemonic, and just need the proof and account.json?

```
#creates account.json in the current path `./`
cargo run -p miner -- create --fix

#or to a different directory
cargo run -p miner -- create --fix --path  my/account/path/
```
#### Make sure the proof is valid

```
#creates account.json in the current path `./`
cargo run -p miner -- create --check --path ./account.json

# if you made an account.json while in test mode you need to have the same env variable
NODE_ENV=test cargo run -p miner -- create --check --path ./account.json
```

2. Answer prompts in wizard
`statement`: a personal statement which will be in Bob's vdf proof preimage.
`ip address`: of nodes (only for validator).

3. Send config manifest file to Alice, offline. 
Find the account.json in the current path, or in the alternative path entered.

#### Alice
1. Alice receives Bob's manifest offline.
2. Alice sends a transaction through the cli tool, with path of manifest.

`make client` for cli tool

From cli tool:

**If End User:**

`account create_user [alice's address, or nth key in wallet] [file ABSOLUTE path to bob's manifest]`

`account create_user 0 /root/manifests/bob.account.json`


**If Validator:**

`account create_validator [alice's address, or nth key in wallet] [file ABSOLUTE path to bob's manifest]`


for example:

`account create_validator 0 /root/manifests/bob.account.json`

