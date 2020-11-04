
# 0L Resources

## Start here

Testing:
https://github.com/OLSF/libra/wiki/Testing-0L

Local Dev Net:
https://github.com/OLSF/libra/wiki/Start-a-network-locally-(libra-swarm)

Connect Client:
https://github.com/OLSF/libra/wiki/Connect-a-client-to-network

## Shortcuts

Build everything

`cargo build --all --bins --exclude cluster-test`

Functional tests

`cd language/move-lang/functional-tests && cargo test 0L`

E2E tests 

`cd language/e2e-tests && cargo xtest -p language-e2e-tests 0L --nocapture`

Start swarm

`cargo run -p libra-swarm -- -n 4 -l -c ~/libra/saved_logs`
for OLv4: 
`cargo run -p libra-swarm -- --libra-node ~/libra/target/debug/libra-node`

Connect a client

`cargo run --bin cli -- -u http://localhost:8080 --waypoint`

## Debug-Net
How to tests the debug-net

[Client and Node QA](https://github.com/OLSF/libra/wiki/LibraClient-Test-Tutorials)

## Reading

Guide to Move Language
https://move-book.com/

