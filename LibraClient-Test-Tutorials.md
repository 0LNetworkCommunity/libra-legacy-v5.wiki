1. build the project
```
cargo build --all --bins --exclude cluster-test
```

Build the Move stdlib
```
cd language/stdlib
cargo run --release
```

2. start swarm
```
cargo run -p libra-swarm -- -s -l 
```
or you can start without `cli` 
```
cargo run -p libra-swarm -- -l
```
if succeed, you can run `help` in `Libra%`

3 create test accounts
```
libra% a c
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:36 testsuite/cli/src/libra_client.rs:268 Verified version change to: 187
Created/retrieved account #0 address c497c9396932b9fa9e5b57bcd86e5150
libra% a m 0 100 GAS
>> Minting coins
"mint.mv"
Mint request submitted
libra% a c
>> Creating/retrieving next account from wallet
INFO 2020-06-21 02:26:55 testsuite/cli/src/libra_client.rs:268 Verified version change to: 236
Created/retrieved account #1 address 3c915db6e17fb6dff408241269ef575b
```
4. send a transfer transaction
```
libra% t 0 1 10 GAS
>> Transferring
"peer_to_peer_with_metadata.mv"
Transaction submitted to validator
To query for transaction status, run: query txn_acc_seq 0 0 <fetch_events=true|false>
```
5. Send Vdf proof
```
libra% ol s 0 aa 100 001eef1120c0b13b46adae770d866308a5db6fdc1f408c6b8b6a7376e9146dc94586bdf1f84d276d5f65d1b1a7cec888706b680b5e19b248871915bb4319bbe13e7a2e222d28ef9e5e95d3709b46d88424c52140e1d48c1f123f2a1341448b9239e40509a604b1c54cc6c2750ae1255287308d7b2dd5353bae649d4b1bcb65154cffe2e189ec6960d5fa88eef4aa4f1c1939ce8b4808c379562a45ffcda8c502b9558c0999a595dddc02601e837634081977be9195345fae0e858b2cf402e03844ccda24977966ca41706e84c3bf4a841c3845c7bb519547b735cb5644fb0f8a78384827a098b3c80432a4db1135e3df70ade040444d67936b949bd17b68f64fde81000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001
```

TODO: Currently #5 produces an error:
```
ERROR 2020-06-21 22:03:36 common/crash-handler/src/lib.rs:38 details = '''panicked at 'attempt to subtract with overflow', testsuite/cli/src/client_proxy.rs:721:46'''
backtrace = '''
   0:        0x10b5df30d - backtrace::backtrace::libunwind::trace::h4a30e0efa58f79ba
                               at /Users/lucas/.cargo/registry/src/github.com-1ecc6299db9ec823/backtrace-0.3.48/src/backtrace/libunwind.rs:86
                           backtrace::backtrace::trace_unsynchronized::h617a863566666d02
                               at /Users/lucas/.cargo/registry/src/github.com-1ecc6299db9ec823/backtrace-0.3.48/src/backtrace/mod.rs:66
   1:        0x10b5df293 - backtrace::backtrace::trace::h80f2bdd30757ad3e
                               at /Users/lucas/.cargo/registry/src/github.com-1ecc6299db9ec823/backtrace-0.3.48/src/backtrace/mod.rs:53
   2:        0x10b5fc477 - backtrace::capture::Backtrace::create::h1b3d726e82ae044c
                               at /Users/lucas/.cargo/registry/src/github.com-1ecc6299db9ec823/backtrace-0.3.48/src/capture.rs:164
   3:        0x10b5fc3b6 - backtrace::capture::Backtrace::new::hd9398e65428d2eee
                               at /Users/lucas/.cargo/registry/src/github.com-1ecc6299db9ec823/backtrace-0.3.48/src/capture.rs:128
   4:        0x10b5aca27 - crash_handler::handle_panic::he2b4ed2d5af7ddc1
                               at /Users/lucas/code/rust/ol/common/crash-handler/src/lib.rs:35
   5:        0x10b5adcc8 - crash_handler::setup_panic_handler::{{closure}}::h36f51f8dece1d1ab
                               at /Users/lucas/code/rust/ol/common/crash-handler/src/lib.rs:27
   6:        0x10d0a2d85 - std::panicking::rust_panic_with_hook::h2cd47f71d6d55501
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/panicking.rs:515
   7:        0x10d0a2872 - rust_begin_unwind
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/panicking.rs:419
   8:        0x10d0e754f - core::panicking::panic_fmt::h299f54c72477a62a
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libcore/panicking.rs:111
   9:        0x10d0e74a7 - core::panicking::panic::ha618f5d9d852c2eb
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libcore/panicking.rs:54
  10:        0x10b70810b - cli::client_proxy::ClientProxy::wait_for_transaction::h9278e4d7da2f689b
                               at /Users/lucas/code/rust/ol/testsuite/cli/src/client_proxy.rs:721
  11:        0x10b701246 - cli::client_proxy::ClientProxy::send_proof::ha9c3634639e4ad91
                               at /Users/lucas/code/rust/ol/testsuite/cli/src/client_proxy.rs:214
  12:        0x10b6d0ee3 - <cli::ol_commands::OLCommandSentProof as cli::commands::Command>::execute::h405f8648033d6e4d
                               at /Users/lucas/code/rust/ol/testsuite/cli/src/ol_commands.rs:44
  13:        0x10b6ae602 - cli::commands::subcommand_execute::h73b869a166a1f895
                               at /Users/lucas/code/rust/ol/testsuite/cli/src/commands.rs:111
  14:        0x10b6d0d6c - <cli::ol_commands::OLCommand as cli::commands::Command>::execute::h8361fe0b471e1abf
                               at /Users/lucas/code/rust/ol/testsuite/cli/src/ol_commands.rs:22
  15:        0x10b591234 - cli::main::hf916c86f167e42ba
                               at /Users/lucas/code/rust/ol/testsuite/cli/src/main.rs:158
  16:        0x10b59f53e - std::rt::lang_start::{{closure}}::h3c62acd9d2c884be
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/rt.rs:67
  17:        0x10d0a3009 - std::rt::lang_start_internal::{{closure}}::h5511f4ff33eba1c4
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/rt.rs:52
                           std::panicking::try::do_call::h543721e5ca15fd56
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/panicking.rs:331
                           std::panicking::try::h0b8089e052776255
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/panicking.rs:274
                           std::panic::catch_unwind::hcd3db81dc85c78ba
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/panic.rs:394
                           std::rt::lang_start_internal::h1069bf3e81ece2dd
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/rt.rs:51
  18:        0x10b59f521 - std::rt::lang_start::hb49ed6e04fb7069b
                               at /rustc/49cae55760da0a43428eba73abcb659bb70cf2e4/src/libstd/rt.rs:67
  19:        0x10b593322 - _main
'''
```
