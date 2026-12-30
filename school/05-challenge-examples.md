# 5. Casi tipici di coding challenge

## Duplicati con HashSet

```rust
pub fn contains_duplicate(nums: Vec<i32>) -> bool {
    use std::collections::HashSet;
    let mut seen = HashSet::new();

    nums.into_iter().any(|x| !seen.insert(x))
}
```

## Two Sum con HashMap

```rust
pub fn two_sum(nums: Vec<i32>, target: i32) -> Vec<i32> {
    use std::collections::HashMap;
    let mut seen = HashMap::new();

    for (i, &x) in nums.iter().enumerate() {
        if let Some(&j) = seen.get(&(target - x)) {
            return vec![j as i32, i as i32];
        }
        seen.insert(x, i);
    }

    vec![]
}
```

## Dimezzare una ricerca ordinata

Quando viene dato un array ordinato o una risposta monotona, partire da `O(n)` o `O(n log n)` potrebbe essere superfluo.

```rust
pub fn first_ge(nums: &[i32], target: i32) -> usize {
    let mut lo = 0;
    let mut hi = nums.len();

    while lo < hi {
        let mid = lo + (hi - lo) / 2;
        if nums[mid] >= target {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    lo
}
```

## Three Sum

Ordinamento + ciclo esterno + due puntatori:

```rust
pub fn three_sum(mut nums: Vec<i32>) -> Vec<Vec<i32>> {
    nums.sort_unstable();
    let mut result = Vec::new();

    for i in 0..nums.len() {
        if i > 0 && nums[i] == nums[i - 1] {
            continue;
        }

        let mut left = i + 1;
        let mut right = nums.len().checked_sub(1).unwrap_or(i);

        while left < right {
            let sum = nums[i] as i64 + nums[left] as i64 + nums[right] as i64;

            match sum.cmp(&0) {
                std::cmp::Ordering::Less => left += 1,
                std::cmp::Ordering::Greater => right -= 1,
                std::cmp::Ordering::Equal => {
                    result.push(vec![nums[i], nums[left], nums[right]]);
                    left += 1;
                    right = right.saturating_sub(1);

                    while left < right && nums[left] == nums[left - 1] {
                        left += 1;
                    }
                    while left < right && nums[right] == nums[right + 1] {
                        right -= 1;
                    }
                }
            }
        }
    }

    result
}
```

## Anagrammi: conteggio fissa

```rust
pub fn is_anagram(s: String, t: String) -> bool {
    if s.len() != t.len() {
        return false;
    }

    let mut freq = [0i32; 26];
    for b in s.bytes() {
        freq[(b - b'a') as usize] += 1;
    }
    for b in t.bytes() {
        let i = (b - b'a') as usize;
        freq[i] -= 1;
        if freq[i] < 0 {
            return false;
        }
    }
    true
}
```

## Parenthesi valida

```rust
pub fn valid_parentheses(s: &str) -> bool {
    let mut stack = Vec::new();

    for b in s.bytes() {
        match b {
            b'(' => stack.push(b')'),
            b'[' => stack.push(b']'),
            b'{' => stack.push(b'}'),
            b')' | b']' | b'}' => {
                if stack.pop() != Some(b) {
                    return false;
                }
            }
            _ => {}
        }
    }

    stack.is_empty()
}
```

## Massimo sottarray contiguo: Kadane

```rust
pub fn max_subarray(nums: &[i32]) -> i32 {
    let mut current = nums[0];
    let mut best = nums[0];

    for &x in &nums[1..] {
        current = current.max(0) + x;
        best = best.max(current);
    }
    best
}
```

## Livello di un albero binario

```rust
use std::collections::VecDeque;

pub fn breadth_first(grid: &[Vec<i32>]) -> i32 {
    let mut queue = VecDeque::new();
    let mut seen = vec![vec![false; grid[0].len()]; grid.len()];

    if grid.is_empty() || grid[0].is_empty() {
        return 0;
    }

    queue.push_back((0usize, 0usize));
    seen[0][0] = true;

    let mut result = 0;
    while let Some((r, c)) = queue.pop_front() {
        result += 1;
        for (dr, dc) in [(1, 0), (-1, 0), (0, 1), (0, -1)] {
            let nr = r as isize + dr;
            let nc = c as isize + dc;
            if nr >= 0 && nc >= 0 {
                let (nr, nc) = (nr as usize, nc as usize);
                if nr < grid.len() && nc < grid[0].len() && !seen[nr][nc] {
                    seen[nr][nc] = true;
                    queue.push_back((nr, nc));
                }
            }
        }
    }

    result
}
```

## Errori da evitare

- Usare `usize` dove serve una differenza negativa.
- Contare caratteri Unicode con `len()` e poi indicizzare `String`.
- Mescolare `i32` e `usize` nelle condizioni e nelle somme.
- Dimenticare il caso vuoto.
- Fare `.clone()` in un ciclo per evitare il borrow checker.
- Aggiungere elementi a una collection mentre la si itera con borrows attive.
- Modificare un `HashMap` durante un'iterazione.
- Usare ricorsione oltre il limite dello stack per input grandi.
- Confondere `&nums[i..j]` con `[i..j]` o indici inclusivi/esclusivi.

## Checklist prima di consegnare

1. Il caso vuoto funziona?
2. Sono gestiti overflow e indici negativi?
3. La complessita soddisfa i limiti?
4. Le operazioni evitano allocazioni inutili?
5. I casi di duplicazione sono gestiti correttamente?
6. Le borrows mutate hanno una lifetime chiara?
