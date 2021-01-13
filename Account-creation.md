## Onboarding
Libra is an account based system. Similar to Ethereum no onchain state exists until a transaction creates the onchain state, meaning another user must send a transaction for a new user being onboarded.

0L has some safety guarantees for rate-limiting against DOS for end-user creation (and additional rate limits against changes to validator lists). 

### Prospective End Users
A prospective end user (Bob) creates an account using the `miner` tool. The miner will produce a VDF proof ("block") targeting 10mins on xxxx CPUs. A manifest file will be created, "user_init.json" which will be used for onboarding.
The tool will create miner config files in [home]/.0L


### Prospective Validators
Prospective validators have additional configurations required onchain, some of which are potentially disruptive validator security (validator universe, validator configs, validator set inclusion). They have a separate wizard in the miner tool.

### Workflow

#### Bob
1. Bob runs wizard
alternatively choosing `user`, or `val`
`miner wizard val`

2. Answer prompts in wizard
`statement`: a personal statement which will be in Bob's vdf proof preimage.
`ip address`: of nodes which will be in consensus (only for validator).

3. Send config manifest file to Alice, offline. 
File located in `[home]/.0L/val_init.json`

#### Alice
1. Alice receives Bob's manifest offline.
2. Alice sends a transaction through the cli tool, with path of manifest.

`make client` for cli tool

From cli tool:

**If End User:**

`account create_user [alice's address, or nth key in wallet] [file ABSOLUTE path to bob's manifest]`

`account create_user 0 /root/manifests/bob.val_init.json`


**If Validator:**

`account create_validator [alice's address, or nth key in wallet] [file ABSOLUTE path to bob's manifest]`


for example:

`account create_validator 0 /root/manifests/bob.val_init.json`

