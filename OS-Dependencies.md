# Quick start
If you are on Ubuntu 20.4 all your dependencies can be installed with `util/setup.sh`

`cd <path/to/libra/source> && . util/setup.sh`

# Dependencies

### Rust:

Rust codebase targets 1.46.0, which is now in the `stable` releases.

`curl https://sh.rustup.rs -sSf | sh -s -- --default-toolchain stable -y`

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