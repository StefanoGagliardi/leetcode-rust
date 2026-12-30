# 1. Sintassi e tipi

## Variabili e mutabilita

In Rust una variabile e immutabile per default:

```rust
let x = 10;       // immutabile
let mut y = 10;   // modificabile
y += 5;

let x = "ombra";  // shadowing: crea una nuova binding dello stesso nome
```

Lo shadowing permette di cambiare tipo o reinterpretare valori:

```rust
let n = "42";
let n: i32 = n.parse().unwrap();
```

## Tipi numerici

| Tipo | Uso |
|---|---|
| `i32` | Default per numeri interi nei challenge |
| `i64` | Evita overflow con somme, indici, conti grandi |
| `usize` | Indici di array e lunghezze |
| `u32`, `u64` | Valori senza segno |
| `f64` | Numeri in virgola mobile |
| `bool` | `true` / `false` |
| `char` | Un singolo carattere Unicode |
| `String` | Stringa posseduta e modificabile |
| `&str` | Vista/porzione di una stringa |

Usa `i64` per somme che potrebbero superare i limiti di `i32`.

```rust
let sum: i64 = nums.iter().map(|&x| x as i64).sum();
```

## Inferenza e conversioni

```rust
let n = 42;       // i32 per numeri interi di default
let n = 42usize;  // usize
let n = n as i64; // conversione esplicita
```

Rust non converte automaticamente numeri e tipi. In competizioni:

```rust
let a: i64 = 10;
let b: i64 = 20;
println!("{}", a + b);
```

## Array, tuple e slice

```rust
let a = [1, 2, 3, 4];       // array di lunghezza fissa
let v = vec![1, 2, 3];      // Vec a lunghezza dinamica
let pair = (10, "rust");    // tuple

let (x, y) = pair;          // destructuring
let first = a[0];
let portion = &a[1..3];     // slice
```

## Funzioni

L'ultima espressione e il valore di ritorno, senza `return`:

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn no_result() {
    println!("niente da restituire");
}
```

Quando serve uscire anticipatamente:

```rust
fn find_positive(x: i32) -> i32 {
    if x <= 0 {
        return 0;
    }
    x
}
```

## `if`, `match` e loop

```rust
let ans = if n >= 0 { n } else { -n };

match n {
    0 => println!("zero"),
    1..=9 => println!("una cifra"),
    _ => println!("altro"),
}

let mut i = 0;
while i < 10 {
    i += 1;
}

for x in 0..10 {
    println!("{x}");
}

let i = loop {
    break 42;
};
```

## Enum e `Option`

`Option<T>` sostituisce un puntatore nullo:

```rust
fn first(v: &[i32]) -> Option<i32> {
    v.first().copied()
}

match first(&[4, 8]) {
    Some(x) => println!("{x}"),
    None => println!("vuoto"),
}
```

Metodi comodi nei challenge:

```rust
let x = Some(5).unwrap_or(0);
let x = None.unwrap_or_default();
let doubled = Some(5).map(|n| n * 2);
```

Usa `unwrap` solo quando l'invariante garantisce il valore. Nelle soluzioni robuste preferisci `ok_or`, `unwrap_or`, `?` o `match`.

## Result ed error handling

```rust
fn parse(s: &str) -> Result<i32, std::num::ParseIntError> {
    s.parse()
}

let n = parse("42")?;
```

`?` propaga un errore dalla funzione. Nel programma principale e spesso utile:

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```
