# push_swap

A 42 (Hive Helsinki) project in C: sort integers using two stacks and as few moves as possible, then print the moves.

All numbers start in stack `a` and must end up there, smallest on top. Stack `b` is a helper. The allowed moves are:

- **Swap** the top two elements with each other: `sa`, `sb`, `ss`
- **Push** the top element to the other stack: `pa`, `pb`
- **Rotate**, the top element goes to the bottom: `ra`, `rb`, `rr`
- **Reverse rotate**: `rra`, `rrb`, `rrr`

## Usage

Build:

```sh
git clone https://github.com/KozhInna/42_push_swap.git
cd 42_push_swap
make
```

Sort some numbers:

```sh
./push_swap 3 2 1   # prints: sa, rra
```

Count the moves:

```sh
ARG="4 67 3 87 23"; ./push_swap $ARG | wc -l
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
