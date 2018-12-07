# Iterators - Functional Programming with Rust

## Chain

`(0..10).chain(10..20)`

Chain concatenates two iterators: `first...second`

## Zip

`(0..10).zip(10..20)`

The zip function combines two iterators into tuple pairs, iterating until the end of the shortest: (a1,b1),(a2,b2)

__Code Example:__
```
fn main() {
    let iterators_zipped = (0..10).zip(10..20);
    println!("{:?}", iterators_zipped);
}
```
__Output:__

```
Zip { a: 0..10, b: 10..20, index: 0, len: 0 }
```