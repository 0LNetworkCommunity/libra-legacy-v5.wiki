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