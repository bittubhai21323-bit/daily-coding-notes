# Rust Day 8 - Vec (Vector)

Date: 2026-12-29

Array ka size fix hota hai, Vec ka size badh-ghat sakta hai.

```rust
fn main() {
    let mut numbers = vec![10, 20, 30];
    numbers.push(40);
    println!("{:?}", numbers);
    println!("length = {}", numbers.len());

    for n in &numbers {
        println!("{}", n);
    }
}
```

## Yaad rakho

- `vec![...]` se Vec banta hai.
- `push()` se naya item end me judta hai, isliye `mut` chahiye.
- `len()` total item batata hai.
- `&numbers` se loop chalane par Vec baad me bhi use ho sakta hai.

## Practice

Ek Vec me 3 doston ke naam daalo, ek naam `push` karo, phir loop se sab print karo.
