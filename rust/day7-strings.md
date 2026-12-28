# Rust Day 7 - Strings

Date: 2026-12-28

## What I learned

- `&str` is fixed text written directly in the code, like `"Namaste"`. It cannot grow.
- `String` is growable text. It is created with `String::from("...")` and can change later.
- `push_str()` adds more text to the end of a `String`. The variable must be `mut` for this.
- `format!()` joins values into a new `String` without printing it.
- `len()` on a string gives its length in bytes, not the number of letters. For plain English text both are the same.

## Example

```rust
fn main() {
    let greeting: &str = "Namaste";

    let mut name = String::from("Boss");
    name.push_str(" ji");

    let message = format!("{} {}!", greeting, name);

    println!("{}", message);
    println!("Length: {}", message.len());
}
```

## Output

```text
Namaste Boss ji!
Length: 16
```

## Note

Use `&str` when the text never changes, and `String` when the text needs to grow or be built while the program runs.
