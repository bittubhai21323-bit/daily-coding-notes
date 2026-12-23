# Rust Day 2 - Functions

A function is a reusable block of code. It can take inputs (parameters)
and return a value.

```rust
fn ghatao(a: i32, b: i32) -> i32 {
    a - b
}

fn jodo(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    println!("{}", ghatao(20, 10)); // 10
    println!("{}", jodo(20, 10));   // 30
}
```

Notes:
- `fn` starts a function.
- `a: i32, b: i32` are the inputs, both whole numbers.
- `-> i32` means the function returns a whole number.
- The last line `a - b` has no semicolon, so its value is returned.
- `main` is where the program starts; it calls the other functions.

Practice: change the numbers in `ghatao(20, 10)` and predict the
answer before running it.
