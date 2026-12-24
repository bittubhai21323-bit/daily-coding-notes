# Rust Day 3 — for loop

Loop matlab ek hi kaam baar-baar, bina baar-baar likhe.

```rust
fn main() {
    for i in 1..=5 {
        println!("{}", i);
    }
}
```

Output (har number alag line me):

```
1
2
3
4
5
```

- `1..=5` matlab 1 se 5 tak, 5 bhi shamil.
- `1..5` likhne se 5 nahi aayega (1, 2, 3, 4).
- `i` har baar ek badhta hai.

## Practice

`5` ki jagah `10` karke chalao — 1 se 10 tak aana chahiye.
Phir ulta ginna try karo: `(1..=5).rev()` se 5, 4, 3, 2, 1.
