# Sccache

WARNING: LG isn't getting any "cache hits" by following steps below.

[Sccache](https://github.com/mozilla/sccache) is intended for CI use cases for projects with many workspaces (crates not included in same path). It DOES seem sccache works for the first time you build a large project  (which is one problem we are having.)
It's not useful for iterative development.

Regarding iterative development case, since all Libra projects are in the same workspace, they can benefit from the incremental compiler.

Your build is very slow on some large components e.g.`librarocksdb`

## Steps

1. Install sccache with brew install sccache, or equivalent.
2. Add an environment variable to your bash profile (e.b. ~/.bash_profile) `export RUSTC_WRAPPER=sccache`
3. restart terminal
4. check sccache is empty: `sccache -s` to show statistics
5. Test it with a smaller build such as `./ol-miner/ cargo build`, then check `sccache -s` again to see if stats changed.
6. Do a larger build and see if there are any "cache hits": `cargo build --all --bins --exclude cluster-test` (WARNING: this one can take up to an hour on some of the dev's machines).

You should see a result like this with `sccache -s`

````
Compile requests                    409
Compile requests executed           282
Cache hits                            0
Cache misses                        282
Cache misses (C/C++)                237
Cache misses (Rust)                  45
Cache timeouts                        0
Cache read errors                     0
Forced recaches                       0
Cache write errors                    0
Compilation failures                  0
Cache errors                          0
Non-cacheable compilations            0
Non-cacheable calls                 123
Non-compilation calls                 4
Unsupported compiler calls            0
Average cache write               0.001 s
Average cache read miss           2.905 s
Average cache read hit            0.000 s
Failed distributed compilations       0

Non-cacheable reasons:
incremental                          90
crate-type                           32
-                                     1

Cache location                  Local disk: "/Users/lucas/Library/Caches/Mozilla.sccache"
Cache size                          274 MiB
Max cache size                       10 GiB
````

Resources:
https://vfoley.xyz/rust-compile-speed-tips/
https://www.reddit.com/r/rust/comments/96pmn5/how_to_alleviate_the_pain_of_rust_compile_times/