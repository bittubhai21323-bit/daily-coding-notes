# Rust Day 9 - HashMap

Date: 2026-12-30

`HashMap` key-value jodi me data rakhta hai, jaise naam -> number.
Vec me index se value milti hai, HashMap me key se milti hai.

## Example

```rust
use std::collections::HashMap;

fn main() {
    let mut marks: HashMap<&str, i32> = HashMap::new();
    marks.insert("physics", 85);
    marks.insert("maths", 90);

    // get() Option deta hai, kyunki key ho bhi sakti hai, nahi bhi
    match marks.get("physics") {
        Some(m) => println!("physics: {}", m),
        None => println!("physics nahi mila"),
    }

    println!("total subjects: {}", marks.len());
}
```

## Yaad rakho

- `use std::collections::HashMap;` pehle likhna padta hai.
- `insert(key, value)` se jodi add hoti hai; wahi key dobara dalo to purani value badal jati hai.
- `get(&key)` `Option` deta hai, seedha value nahi.
- Order fix nahi hota, HashMap apne hisaab se rakhta hai.
