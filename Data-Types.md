Data Types
==========

Rust is not much different than interpreted languages trying to
guess what's the type while assigning a name, if looks like an integer,
then it is an integer, float, etc.

But, it also has an option to explicitly set the type using the notation
`<name>: <type>`

```rust
let _f: f64 = 6.4
```

Why is this important? Because at some point the compiler would not be
able to 'do what I mean'™ on cases where the programmer mean `u8` when it
has `i32`as the type for a `1`.

Of course, if you try to fool the compiler while declaring the types, you'll be
caught immediately:

```bash
   Compiling variables v0.1.0 (file:///Users/esparta/repos/learning/rust/variables)
error[E0308]: mismatched types
 --> src/main.rs:3:30
  |
3 |     let _fool_me_once: f64 = 2;
  |                              ^ expected f64, found integral variable
  |
  = note: expected type `f64`
             found type `{integer}`

error: aborting due to previous error

error: Could not compile `variables`.
```