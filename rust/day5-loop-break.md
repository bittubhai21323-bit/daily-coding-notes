# Rust Day 5 — `loop`, `break` aur `continue`

`loop` bina shart ke baar-baar chalta hai.
Use rokne ke liye `break` lagana padta hai.

```rust
fn main() {
    let mut count = 0;

    loop {
        count = count + 1;

        if count == 3 {
            continue;
        }

        println!("{}", count);

        if count >= 5 {
            break;
        }
    }
}
```

Output (har number alag line me):

```
1
2
4
5
```

- `loop { ... }` — jab tak `break` na mile, chalta rahega.
- `break` — loop ko wahi rok deta hai.
- `continue` — is baar ka bacha hua kaam chhod kar agli baar par chala jata hai.
  Isiliye `3` print nahi hua.
- `loop` me `break` bhool gaye to program kabhi nahi rukega (infinite loop).

## Practice

`continue` wali shart `count == 3` se badal kar `count == 2` karo —
output 1, 3, 4, 5 aana chahiye.
Phir `count >= 5` ko `count >= 3` karo aur dekho loop kahan rukta hai.
