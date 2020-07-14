Below is a sample move module (to be placed in `language/stdlib/modules/OL`) that shows how to store structs and data with certain accounts.
```
address 0x0{
    module PersistenceTrial{
        use 0x0::Vector;
        use 0x0::Transaction;
    
        // Definition of thing to be stored
        resource struct State{
          hist: vector<u8>,
        }
    
        // Initialize the struct to be empty and put it in the desired account
        public fun initialize(){
          move_to_sender<State>(State{ hist: Vector::empty() });
        }
    
        // Sample insert into the struct
        public fun add_stuff() acquires State {
          let st = borrow_global_mut<State>(Transaction::sender());
          let s = &mut st.hist;
    
          Vector::push_back(s, 1);
          Vector::push_back(s, 2);
          Vector::push_back(s, 3);
        }
    
        // Sample remove from the struct
        public fun remove_stuff() acquires State{
          let st = borrow_global_mut<State>(Transaction::sender());
          let s = &mut st.hist;
    
          Vector::pop_back<u8>(s);
          Vector::pop_back<u8>(s);
          Vector::remove<u8>(s, 0);
        }
    
        // Other sample functions to operate on the struct

        public fun isEmpty(): bool acquires State {
          let st = borrow_global<State>(Transaction::sender());
          Vector::is_empty(&st.hist)
        }
    
        public fun length(): u64 acquires State{
          let st = borrow_global<State>(Transaction::sender());
          Vector::length(&st.hist)
        }
    
        public fun contains(num: u8): bool acquires State {
          let st = borrow_global<State>(Transaction::sender());
          Vector::contains(&st.hist, &num)
        }
    }
}
```