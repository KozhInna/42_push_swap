# push_swap

A 42 (Hive Helsinki) project in C: sort integers using two stacks and as few moves as possible, then print the moves.

All numbers start in stack `a` and must end up there, smallest on top. Stack `b` is a helper. The allowed moves are swap (`sa`, `sb`, `ss`), push (`pa`, `pb`), rotate (`ra`, `rb`, `rr`) and reverse rotate (`rra`, `rrb`, `rrr`).

## Usage

```sh
git clone https://github.com/KozhInna/42_push_swap.git
cd 42_push_swap
make
./push_swap 3 2 1   # prints: sa, rra

ARG="4 67 3 87 23"; ./push_swap $ARG | wc -l   # count the moves
```

Invalid input, such as non-integers or duplicates, prints `Error`.

## Data structures

- **Two circular buffers** (fixed-size arrays) for the stacks. Moves take constant time, and nothing is allocated during sorting.
- **Ranks instead of raw values** (`42 -7 1000` → `2 1 3`). This removes negative numbers and keeps the bit count small for radix sort.

## Algorithms

The method depends on the input size, to keep the move count low.

| Elements | Method | Why |
|---|---|---|
| 2–3 | Hard-coded cases | At most two moves |
| 4–5 | Push the smallest to `b`, sort three, push back | Reuses the three-element sort |
| 6–100 | Split by value range into `b`, then bring back the largest first | Far fewer moves than radix at this size |
| over 100 | Binary radix sort | O(n log n) moves, predictable |
