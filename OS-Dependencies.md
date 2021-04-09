# Quick start
If you are on Ubuntu 20.4 all your dependencies can be installed with `util/setup.sh`

`cd <path/to/libra/source> && . util/setup.sh`

# Dependencies

### Installing Rust:

Rust codebase targets 1.46.0, which is now in the `stable` releases.

`curl https://sh.rustup.rs -sSf | sh -s -- --default-toolchain stable -y`

### Rust compile helpers

- sccache
Full guide here: https://github.com/OLSF/libra/wiki/Improve-Rust-compile-times-with-sccache


### Build dependencies:
- clang
- llvm
- libgmp-dev
- pkg-config
- libssl-dev
- lld

### Node management dependencies (Makefile):
- cmake
- jq 
- secure-delete 
- toml-cli (cargo install toml-cli)