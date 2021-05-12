
How to test Chain upgrades locally with swarm.
Read some background on how to run 0L tooling with swarm: [link]


# Prepare Env
## Pull the previous version
Choose a version that is currently in production.

## Build stdlib

## Start Swarm

## Checkout new version, with proposed stdlib

## Compile stdlib

## Send upgrade transaction
NOTE: If you are starting swarm with N validators, you'll need to send N transactions. There are currenly fixtures/mnemonics for 4 personas, so it should be less than that.

```
cargo r -p txs -- --swarm-path ./swarm_temp --swarm-persona alice oracle-upgrade
```