# 3. Collezioni, stringhe e iterators

## Vec

```rust
let mut v = vec![3, 1, 2];
v.push(4);
v.pop();
v.sort();
v.sort_by(|a, b| b.cmp(a));

let len = v.len();
let first = v.first().copied();
v.retain(|&x| x % 2 == 0);
```

Accesso:

```rust
v[0]             // panics se fuori limite
v.get(0)         // Option<&i32>
v.get_mut(0)     // Option<&mut i32>
```

Allocazione avanzata:

```rust
let mut v = Vec::with_capacity(1_000_000);
v.extend(0..100);
```

## Stringhe

Una `String` UTF-8 non puo essere indicizzata come una slice di byte:

```rust
let s = String::from("rust");
let c = s.chars().next();
```

Costruzione e parsing:

```rust
let s = "42".to_string();
let n: i32 = s.parse().unwrap();
let s: String = vec!["a", "b"].join(",");
```

Split e trim:

```rust
let words: Vec<&str> = " a b c ".split_whitespace().collect();
let parts: Vec<&str> = "a,b,c".split(',').collect();
let s = "  hello  ".trim();
```

Per ASCII nei challenge:

```rust
let bytes = s.as_bytes();
let freq = [0usize; 26];
```

## HashMap

```rust
use std::collections::HashMap;

let mut freq = HashMap::new();
for x in nums {
    *freq.entry(x).or_insert(0) += 1;
}

if let Some(count) = freq.get(&7) {
    println!("{count}");
}
```

Copy frequenze:

```rust
let seen = freq.contains_key(&x);
```

## HashSet

```rust
use std::collections::HashSet;

let mut seen = HashSet::new();
for x in nums {
    if !seen.insert(x) {
        println!("duplicato");
    }
}
```

## BTreeMap e BTreeSet

Sono ordinati, quindi hanno complessita `O(log n)`:

```rust
use std::collections::{BTreeMap, BTreeSet};

let mut map = BTreeMap::new();
map.insert(3, "tre");
map.insert(1, "uno");

let mut set = BTreeSet::new();
set.insert(4);
set.remove(&4);
```

## Heap

`BinaryHeap<T>` e una max-heap:

```rust
use std::collections::BinaryHeap;

let mut heap = BinaryHeap::from(vec![3, 1, 5]);
while let Some(x) = heap.pop() {
    println!("{x}");
}
```

Min-heap: usa l'inverso di un valore:

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

let mut heap = BinaryHeap::new();
heap.push(Reverse(7));
heap.push(Reverse(2));
let smallest = heap.pop().unwrap().0;
```

## Iterators

```rust
let sum: i32 = (0..10).sum();
let squares: Vec<i32> = (1..=5).map(|x| x * x).collect();
let evens: Vec<i32> = (0..10).filter(|x| x % 2 == 0).collect();
let count = nums.iter().filter(|&&x| x > 0).count();
```

Enumerare:

```rust
for (i, &x) in nums.iter().enumerate() {
    println!("{i}: {x}");
}
```

Zippare:

```rust
for (a, b) in nums1.iter().zip(nums2.iter()) {
    println!("{a}, {b}");
}
```

## Slices utili

```rust
let mx = nums.iter().copied().max().unwrap_or(0);
let mn = nums.iter().copied().min().unwrap_or(0);
nums.iter().position(|&x| x == target);
nums.windows(2).for_each(|w| println!("{}", w[0] + w[1]));
```
