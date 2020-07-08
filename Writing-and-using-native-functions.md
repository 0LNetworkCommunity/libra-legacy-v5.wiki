Move is very limited in what functionality it provides us. Sometimes, it's convenient to write code in the rust language due to the increased functionality. This is done using _native_ functions in move. A very brief description on native functions can be found [here](https://move-book.com/syntax-basics/function.html#native-functions) in the move book.

## Implementing native functions in 0L

### Step 1
Start by declaring the native function in the corresponding move module. For example, in `language/stdlib/modules/OL/vdf.move`:
```
native public fun verify(challenge: &vector<u8>, difficulty: &u64, alleged_solution: &vector<u8>): bool;
```
This can be used in move code just like any other function defined in move.

### Step 2
The rust implementation of the native function should be written in `language/move-vm/natives/src/filename.rs` where your function will be written in the file `filename.rs`. For example, see `language/move-vm/natives/src/vdf.rs` and the verify function.
