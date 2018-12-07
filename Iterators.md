# Iterators - Functional Programming with Rust

## Chain

`(0..10).chain(10..20)`

### Description
Chain concatenates two iterators: `first...second`


## Zip

`(0..10).zip(10..20)`

### Description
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

## Enumerate

`(0..10).enumerate()`

### Description
The `enumerate` function is a special case of zip that creates numbered tuples (0,a1),(1,a2)

__Code Example:__
```
fn main() {
    let enumerate = (0..10).enumerate();
    println!("{:?}", enumerate);
    let zip = (0..10).zip(10..20);
    let enumerate_zip = zip.enumerate();
    println!("{:?}", enumerate_zip);
}
```
__Output:__

```
Enumerate { iter: 0..10, count: 0 }
Enumerate { iter: Zip { a: 0..10, b: 10..20, index: 0, len: 0 }, count: 0 }
```