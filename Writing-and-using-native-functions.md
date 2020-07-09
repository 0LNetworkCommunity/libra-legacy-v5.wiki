Move is very limited in what functionality it provides us. Sometimes, it's convenient to write code in the rust language due to the increased functionality. This is done using _native_ functions in move. A very brief description on native functions can be found [here](https://move-book.com/syntax-basics/function.html#native-functions) in the move book. Note: this wiki page assumes the proper imports for code snippets.

## Implementing native functions in 0L

### Step 1
Start by declaring the native function in the corresponding move module. For example, in `language/stdlib/modules/OL/vdf.move`:
```
native public fun verify(challenge: &vector<u8>, difficulty: &u64, alleged_solution: &vector<u8>): bool;
```
This can be used in move code just like any other function defined in move.

### Step 2
The rust implementation of the native function should be written in `language/move-vm/natives/src/filename.rs` where your function will be written in the file `filename.rs`. For example, see `language/move-vm/natives/src/vdf.rs` and the verify function. The function's inputs and output must be wrapped in a certain format to allow them to be sent between rust and move. Otherwise, the body of the function can be written in rust as normal.

#### Accepting Inputs
As seen in the example files, the inputs of the function will be `context: &impl NativeContext, ty_args: Vec<Type>, mut arguments: VecDeque<Value>`. Where `ty_args` will be a vector of currency type tags from move. For example, a native function corresponding to the move function `fun pay<LBR, GAS>()` would require `ty_args` to be a size two vector containing the currency tags for `LBR` and `GAS`. Similarly, `arguments` will be a vector of arguments of a type which allows interfacing between move and rust. These inputs can be popped from the vector and parsed as shown below. Once parsed, they can be used as desired normally in rust.
```
pub fn function_name(context: &impl NativeContext, ty_args: Vec<Type>, mut arguments: VecDeque<Value>) -> VMResult<NativeResult> {
    // Below parses the last input to the move function as a vector of type u8
    // Reference is used (as opposed to Value) below because the move argument being passed in
    // is a reference instead of the actual object.
    let example_vec = pop_arg!(arguments, Reference).read_ref()?.value_as::<Vec<u8>>()?;
    ... code here ...
}
```

#### Returning Outputs
Once the desired functionality has been written, it must be parsed and packaged so that move can understand the outputs. To do this, the actual outputs will be packaged into a `VMResult<NativeResult>` object. Any return values must be supported by move to be passed from rust to move. All return values should be put into a vector of type `Value`, whose components can be initialized using the corresponding init functions (e.g. `Value::address(addr)` will initialize an `address` `Value` and `Value::bool(var)` will initialize a `bool` `Value`).

--------------WORK IN PROGRESS-------------------

Final Notes:
- Be careful when using `assert` statements in rust. While `Transaction::assert(false, 0)` in move just causes the transaction to abort, an `assert!(false)` in rust will cause panick and will fail functional tests. When possible, asserts, checks, and confirmations should be done in move-space.