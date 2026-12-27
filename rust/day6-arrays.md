# Rust Day 6 - Arrays

Date: 2026-12-27

## What I learned

- An array in Rust has a fixed size. Once created, elements cannot be added or removed.
- All elements in an array must have the same type.
- Indexing starts at 0, so the first element is `arr[0]`.
- `arr.len()` gives the total number of elements.
- A `for` loop can go through every element one by one.

## Example

```rust
fn main() {
    let marks = [80, 75, 90, 65];

    println!("First mark: {}", marks[0]);
    println!("Total subjects: {}", marks.len());

    for mark in marks {
        println!("Mark: {}", mark);
    }
}
```

## Output

```text
First mark: 80
Total subjects: 4
Mark: 80
Mark: 75
Mark: 90
Mark: 65
```

## Note

Accessing an index outside the array, like `marks[10]`, causes a panic at runtime. Always stay within `0` to `len() - 1`.
