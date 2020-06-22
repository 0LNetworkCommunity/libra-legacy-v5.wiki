# functional tests
Evaluates Move modules. This exists primarily for testing Move Stdlib files. Tests are written in Move. There are declarations to set up simple mocks, and perform basic system level checks.

Notable exceptions: any test that requires a system level information that is not included in the basic checks, needs to be tested with e2e. E.g. If you need information about the validator-set from blockmetadata. This will not be available in functional-tests, because there is only a "faked" VM with state inserted, and that state does not include validator-sets (as of Jun 20 2020).

Run with:

``` 
# build your stdlib files first
cd language/stdlib
cargo run -- --no-doc
# run the tests
cd language/move-lang/functional-tests
cargo test [optional: test or directory name]
```


# e2e tests
Can test transactions and simulate a network with 10 validators. These tests exist primarily to check system properties by submitting transactions. Tests are written in Rust

Run with:
```
# build your stdlib files first
cd language/stdlib
cargo run -- --no-doc

# run tests 
cd language/e2e-tests
cargo xtest -p language-e2e-tests [optional: test name]
```

## Writing tests:
Different than Cargo. New test are not automatically discovered on test runs. You must update `e2e-tests/src/tests.rs` with the FILENAME of your test which sits in `e2e-test/src/tests`
