# Rust Day 4 — while loop aur `mut`

`for` loop me pehle se pata hota hai kitni baar chalega.
`while` loop tab tak chalta hai jab tak shart (condition) sahi hai.

```rust
fn main() {
    let mut count = 1;

    while count <= 5 {
        println!("{}", count);
        count = count + 1;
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

- `let mut count = 1;` — `mut` matlab value baad me badal sakti hai.
  Bina `mut` ke `count = count + 1;` par error aayega.
- `while count <= 5` — jab tak count 5 ya usse chhota hai, loop chalega.
- Har baar `count` ek badhta hai, isliye loop rukta hai.
  Agar badhana bhool gaye to loop kabhi nahi rukega (infinite loop).

## Practice

`5` ki jagah `3` karke chalao — 1, 2, 3 aana chahiye.
Phir `count = count + 2;` karke dekho — 1, 3, 5 aayega.
