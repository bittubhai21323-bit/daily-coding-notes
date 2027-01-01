# Rust Day 11 - Result

`Result<T, E>` is used when an operation can succeed or fail.

- `Ok(value)` means success.
- `Err(error)` means failure, with a reason.
- It is similar to `Option`, but `Err` also tells why it failed.

## Example

```rust
fn divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("cannot divide by zero"))
    } else {
        Ok(a / b)
    }
}

fn main() {
    match divide(10, 2) {
        Ok(result) => println!("Result: {result}"),
        Err(message) => println!("Error: {message}"),
    }
}
```

## Practice

Try `divide(10, 0)` and check that the error message prints.
