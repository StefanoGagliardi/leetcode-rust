# Rust per Coding Challenge

Questa cartella raccoglie una guida pratica per risolvere problemi in Rust. Il livello assume familiarita con C++: il focus e sulle differenze idiomatiche, la ownership, i tipi comuni e i pattern ricorrenti nei contest.

## Indice

1. [Sintassi e tipi](01-syntax-types.md)
2. [Ownership, borrowing e memoria](02-ownership-memory.md)
3. [Collezioni, stringhe e iterators](03-collections-strings.md)
4. [Algoritmi, strutture dati e complessita](04-algorithms-data-structures.md)
5. [Casi tipici di coding challenge](05-challenge-examples.md)

## Esercizio mentale rapido

- Hai bisogno di modificare una variabile? Usa `&mut T`.
- Hai bisogno solo di leggerla? Usa `&T`.
- Hai bisogno di trasferirne la proprieta? Passa `T`.
- Hai bisogno di una chiave veloce? Usa `HashMap<K, V>` o `HashSet<T>`.
- Hai bisogno del massimo/minimo ordinato? Usa `BTreeMap`, `BinaryHeap` o un `Vec` ordinato.
- Il test ha vincoli grandi? Verifica prima complessita temporale e memoria.

## Struttura di una soluzione LeetCode

```rust
impl Solution {
    pub fn example(nums: Vec<i32>) -> i32 {
        // Conversione input: i32 di solito e sufficiente.
        let mut ans = 0;

        for x in nums {
            ans = ans.max(x);
        }

        ans
    }
}

fn main() {
    println!("{}", Solution::example(vec![1, 7, 3]));
}
```
