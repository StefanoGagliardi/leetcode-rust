# 2. Ownership, borrowing e memoria

## Regole fondamentali

1. Ogni valore ha un solo owner.
2. Un owner alla volta puo essere trasferito.
3. Si puo prestare con uno solo dei due casi:
   - molte borrows immutabili `&T`;
   - una sola borrow mutabile `&mut T`.

4. Le referenze devono essere valide finche sono usate.

```rust
let s = String::from("hello");
let s2 = s; // ownership trasferita: s non e piu utilizzabile
// println!("{s}") -> errore
```

Si possono usare borrows:

```rust
let s = String::from("hello");
let len = s.len();
println!("{s}, lunghezza {len}");
```

## C++ vs Rust

| C++ | Rust |
|---|---|
| `T*` / referenza | `&T` o `&mut T` |
| Puntatore nullo possibile | `Option<&T>` |
| `T&` | `&T` |
| `T&&` / move | trasferimento per assegnazione |

Nel passaggio a funzioni:

```rust
fn len(s: &str) -> usize { s.len() }
fn push(v: &mut Vec<i32>, x: i32) { v.push(x) }
fn consume(v: Vec<i32>) -> usize { v.len() }
```

## Pattern frequenti

Prestare una slice invece di un `Vec`:

```rust
fn sum(v: &[i32]) -> i32 {
    v.iter().sum()
}

let v = vec![1, 2, 3];
println!("{}", sum(&v));
```

Restituire una modifica allocando un nuovo valore:

```rust
fn double(v: &[i32]) -> Vec<i32> {
    v.iter().map(|&x| x * 2).collect()
}
```

Modificare in place usando una borrow mutabile:

```rust
fn double_in_place(v: &mut [i32]) {
    for x in v {
        *x *= 2;
    }
}
```

## Cloni

`.clone()` copia un valore posseduto. Nei challenge puo semplificare il codice, ma e una vera copia potenzialmente costosa:

```rust
let a = vec![1, 2, 3];
let b = a.clone(); // O(n)
```

## Contenitori che modificano ownership

Questi passano la proprieta degli elementi:

```rust
let v = vec![String::from("a"), String::from("b")];
for s in v {
    println!("{s}");
}

// let mut v = ...;
// v.pop() restituisce Option<T>
```

Quando serve usare indici senza muovere elementi:

```rust
let v = vec![String::from("a"), String::from("b")];
for i in 0..v.len() {
    println!("{}", v[i]);
}
```

## Borrow checker nei due puntatori

In molti problemi a due cursori basta modificare il valore tramite indice:

```rust
fn reverse(v: &mut [i32]) {
    let mut left = 0;
    let mut right = v.len().saturating_sub(1);

    while left < right {
        v.swap(left, right);
        left += 1;
        right -= 1;
    }
}
```

Se si tengono due borrows mutabili dello stesso elemento, il codice fallisce. Spesso si risolve con indici o temporanei.

## Stack, heap e Box

- Valori di dimensione nota come `i32`, tuple piccole o array semplici vivono tipicamente nello stack.
- `Vec`, `String`, `HashMap` possiedono dati nell'heap.
- `Box<T>` possiede un valore nell'heap con dimensione nota.
- `Rc<T>` permette ownership condiviso in una sola thread.
- `Arc<T>` permette ownership condiviso tra thread.

Le liste, alberi e grafi dinamici spesso usano `Box`, `Rc<RefCell<T>>` o indici + `Vec`.

Per challenge preferisci i tipi piu semplici:

```rust
struct Node {
    val: i32,
    left: Option<Box<Node>>,
    right: Option<Box<Node>>,
}
```
