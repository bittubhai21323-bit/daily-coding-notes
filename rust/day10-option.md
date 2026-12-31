# Rust Day 10 - Option

`Option<T>` ka matlab hai: value ho bhi sakti hai, nahi bhi.
Rust me `null` nahi hota, isliye ye use hota hai.

Kal ke HashMap me `get()` bhi `Option` hi deta hai -
key mili to `Some(value)`, nahi mili to `None`.

```rust
fn main() {
    let marks: Option<i32> = Some(85);

    match marks {
        Some(m) => println!("Marks: {}", m),
        None => println!("Marks nahi mile"),
    }

    // if let - sirf Some wala case chahiye ho to
    if let Some(m) = marks {
        println!("Dobara: {}", m);
    }

    // unwrap_or - None ho to default value
    let empty: Option<i32> = None;
    println!("Default: {}", empty.unwrap_or(0));
}
```

Yaad rakho:
- `Some(value)` = value hai
- `None` = value nahi hai
- `unwrap()` bina check ke use karne se program crash ho sakta hai,
  isliye `match`, `if let` ya `unwrap_or` zyada safe hai.
