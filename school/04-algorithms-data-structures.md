# 4. Algoritmi, strutture dati e complessita

## Complessita

| Complessita | Esempio |
|---|---|
| `O(1)` | accesso a indice, media HashMap |
| `O(log n)` | ricerca binaria, heap |
| `O(n)` | scansione, prefix sum |
| `O(n log n)` | ordinamento |
| `O(n^2)` | doppio ciclo senza ottimizzazione |
| `O(2^n)` | subset, ricorsione esponenziale |

## Due puntatori

```rust
fn two_sum_sorted(nums: &[i32], target: i32) -> Option<(usize, usize)> {
    let mut left = 0;
    let mut right = nums.len().checked_sub(1)?;

    while left < right {
        let sum = nums[left] + nums[right];
        if sum == target {
            return Some((left, right));
        }
        if sum < target {
            left += 1;
        } else {
            right -= 1;
        }
    }
    None
}
```

## Finestra scorrevole

```rust
fn max_sum(v: &[i32], k: usize) -> i64 {
    if v.len() < k || k == 0 {
        return 0;
    }

    let mut sum: i64 = v[..k].iter().map(|&x| x as i64).sum();
    let mut best = sum;

    for i in k..v.len() {
        sum += v[i] as i64 - v[i - k] as i64;
        best = best.max(sum);
    }

    best
}
```

## Ricerca binaria

```rust
fn lower_bound(nums: &[i32], target: i32) -> usize {
    let mut lo = 0usize;
    let mut hi = nums.len();

    while lo < hi {
        let mid = lo + (hi - lo) / 2;
        if nums[mid] < target {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }

    lo
}
```

Per cercare la prima soluzione valida su una proprieta monotona:

```rust
fn first_true(ok: impl Fn(usize) -> bool, lo: usize, hi: usize) -> usize {
    let mut lo = lo;
    let mut hi = hi;
    while lo < hi {
        let mid = lo + (hi - lo) / 2;
        if ok(mid) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    lo
}
```

## Somme e differenze prefisse

```rust
let mut prefix = vec![0i64; nums.len() + 1];
for i in 0..nums.len() {
    prefix[i + 1] = prefix[i] + nums[i] as i64;
}

// [l, r] inclusivo
let sum = prefix[r + 1] - prefix[l];
```

## DFS ricorsivo

```rust
fn dfs(v: &[Vec<usize>], node: usize, seen: &mut [bool]) {
    if seen[node] {
        return;
    }
    seen[node] = true;

    for &next in &v[node] {
        dfs(v, next, seen);
    }
}
```

## BFS

```rust
use std::collections::VecDeque;

fn bfs(graph: &[Vec<usize>], start: usize) -> Vec<i32> {
    let mut dist = vec![-1i32; graph.len()];
    let mut queue = VecDeque::new();
    dist[start] = 0;
    queue.push_back(start);

    while let Some(node) = queue.pop_front() {
        for &next in &graph[node] {
            if dist[next] == -1 {
                dist[next] = dist[node] + 1;
                queue.push_back(next);
            }
        }
    }

    dist
}
```

## Grafi

Representazioni comuni:

```rust
// Lista di adiacenza
let graph: Vec<Vec<usize>>;

// Matrice
let matrix: Vec<Vec<i32>>;

// Griglia
let grid: Vec<Vec<char>>;
let directions = [(1, 0), (-1, 0), (0, 1), (0, -1)];
```

## Dynamic programming

```rust
fn climb(n: usize) -> i64 {
    if n == 0 {
        return 1;
    }

    let mut dp = vec![0i64; n + 1];
    dp[0] = 1;
    for i in 1..=n {
        dp[i] += dp[i - 1];
        if i >= 2 {
            dp[i] += dp[i - 2];
        }
    }
    dp[n]
}
```

Ottimizzazione della memoria:

```rust
fn climb_two_values(n: usize) -> i64 {
    let (mut a, mut b) = (1i64, 1i64);
    for _ in 2..=n {
        let next = a + b;
        a = b;
        b = next;
    }
    b
}
```
