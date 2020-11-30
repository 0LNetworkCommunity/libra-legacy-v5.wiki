For e2e Testing
The e2e test simulates the oracle process, by updating the stdlib to include a new function, foo().

Generate fixtures.
- on every major Stdlib upgrade (including renaming of structs), new fixtures for e2e tests need to be generated.
The main fixtures is a fixture_upgraded_stdlib.mv.
The important feature of this file is that it is essentially identical to the stdlib (in development) with one exception, it contains a function foo() which is only located in it.



- Uncomment the code at the end of Upgrade, which includes foo()
- Run the stdlib compiler to include stdlib with the dummy function in Upgrade.

- 
cargo run --release -- --create-upgrade-payload

- copy file from stdlib/staged/stdlib.mv, to stdlib/tests/fixture_upgraded_stdlib.mv

Important, you must now comment the code again in Upgrade, and rebuild stdlib again.  Otherwise the e2e test will be starting from an stdlib which includes foo(), when it should not.
