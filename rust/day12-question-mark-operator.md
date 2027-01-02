# Rust Day 12 — The `?` operator

Date: 2027-01-02

Yesterday I learned `Result<T, E>`: `Ok(value)` for success, `Err(error)` for failure.
Writing a full `match` for every `Result` gets long. The `?` operator is the short way.

## What `?` does

- On `Ok(value)`, `?` gives me the value and the code continues.
- On `Err(error)`, `?` returns the error from the current function immediately.
- So the function using `?` must itself return a `Result` (with a matching error type).

## Example

```rust
fn parse_number(text: &str) -> Result<i32, std::num::ParseIntError> {
    let number: i32 = text.trim().parse()?;
    Ok(number * 2)
}

fn main() {
    match parse_number(" 21 ") {
        Ok(value) => println!("Double is {}", value), // Double is 42
        Err(error) => println!("Not a number: {}", error),
    }
}
```

Here `parse()?` means: if parsing fails, return that `ParseIntError` right away;
if it succeeds, `number` holds the parsed `i32`.

## Practice idea

Try `parse_number("abc")` and see the `Err` branch print.
Then change the function to add 100 instead of doubling.

## Remember

- `?` only works inside a function returning `Result` (or `Option`).
- It is not error handling by itself — the caller still decides what to do with the `Err`.
