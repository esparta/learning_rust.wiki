This is the boring part til now. On Rust you should follow the rules:

- All the elements should be the same type
- As immutable, the size of the array can't be expanded, nor shrink (nice!)

What happen when any of the elements has a different type? The compiler nags
and refuse to continue working:

```bash
   Compiling variables v0.1.0 (file:///Users/esparta/repos/learning/rust/variables)
error[E0308]: mismatched types
 --> src/main.rs:4:30
  |
4 |     let array = [1, 2, 3, 5, 1.0];
  |                              ^^^ expected integral variable, found floating-point variable
  |
  = note: expected type `{integer}`
             found type `{float}`

error: aborting due to previous error

error: Could not compile `variables`.
```