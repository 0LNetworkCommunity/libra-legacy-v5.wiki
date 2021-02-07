# Reproduction

branch `break-upgrade`

## Creating a breaking stdlib binary
The module Epoch.move has a breaking version called Epoch.break, for testing.

A stdlib binary is created using the .break version, and is placed in /fixtures/upgrade_payload/break_stdlib.mv

To simulate a change of schema (which breaks stdlib upgrades) the Epoch.break adds a `dummy: bool` to the struct Timer. This causes an unrecoverable failure on the network.
 
```
  resource struct Timer { 
    epoch: u64,
    height_start: u64,
    seconds_start: u64,
    //// TESTING UPGRADE ///
    dummy: bool,
  }
```

## With Swarm

1. Start a swarm of one validator, [link to instructions].
2. Swarm will prompt for mnemonic. Use `alice` account (see fixtures/mnemonic/alice.mnem file for mnemonic).
3. Submit upgrade tx using the fixtures/upgrade_payload/break_stdlib.mv binary in the transaction.

`oracle upgrade 0 /root/libra/fixtures/upgrade_payload/break_stdlib.mv`

In the log file `swarm_temp/logs/0.log` you should see:

```
CORE DUMP
```

## With e2e tests

Run the test_breaking_upgrade test, which simulates four validators, with three voting. 

`/e2e_testsuite> cargo test test_breaking_upgrade`

You should then see:

````
'Executing block prologue should succeed: ERROR { status_code: UNEXPECTED_ERROR_FROM_KNOWN_MOVE_FUNCTION }
```