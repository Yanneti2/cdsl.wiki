## Description

`JacobsonRank` is a compact data structure built on top of a
[bitVector](Gonzalo-4-Bitvectors) that supports `rank` and `select` queries in
$O(1)$ time. It implements the structure described in Jacobson
(1989) and further developed in Navarro's *Compact Data Structures*.

Given a bitvector $B[1,n]$:

- $rank_v(B, i)$ returns the number of occurrences of bit $v \in
  \{0,1\}$ in $B[1,i]$
- $select_v(B, j)$ returns the position of the $j$-th occurrence
  of bit $v$ in $B$

> **Note:** `JacobsonRank` does not copy or own the bitvector.
> You must pass the same `bitVector*` used during construction to
> every query. Modifying the bitvector after construction leads to
> undefined behavior.

## Structure

The rank structure uses two precomputed layers:

- **Layer 1** stores the cumulative popcount at the start of each
  *chunk1* (large block). Its size is $\lceil n / chunk_1 \rceil$.
- **Layer 2** stores the popcount relative to the enclosing chunk1,
  at the start of each *chunk2* (small block). Its size is
  $\lceil n / chunk_2 \rceil$.

A rank query then combines both layers with a popcount over the
remaining bits inside the current chunk2, making it $O(1)$.

The select structure is optional and built separately via
`build_select0` / `build_select1`. It stores sample positions every
$j = \lceil \log n \cdot \ln n \rceil$ occurrences, which are used
to narrow the binary search over the rank layers.

### Chunk size variants

The chunk sizes are controlled at compile time via preprocessor
flags:

| Flag | chunk1 | chunk2 | Notes |
|---|---|---|---|
| `-D _nbits` | $w^2$ | $w$ | Default; $w$ = word size (64 on 64-bit) |
| `-D _log` | $\lfloor \log n \rfloor \cdot \lceil \log n \rceil$ | $chunk_1 / \lceil \log n \rceil$ | Theoretically optimal |
| `-D _nbits512` | $512 \cdot w$ | $w$ | Larger blocks, fewer layer1 entries |

Exactly one flag must be defined at compile time. Defining none
will cause a build error (chunk sizes left uninitialized).

## Operations

- `JacobsonRank(B*)`: Builds the rank structure over bitvector `B`.
  $O(n)$ time and $o(n)$ extra space.
- `ull rank1(B*, i)`: Returns $rank_1(B, i)$. $O(1)$.
- `ull rank0(B*, i)`: Returns $rank_0(B, i) = i - rank_1(B, i)$.
  $O(1)$.
- `void build_select1(B*)`: Builds the auxiliary select structure
  for bit 1. Call before using `select1`. $O(n)$.
- `void build_select0(B*)`: Same for bit 0. $O(n)$.
- `ull select1(B*, j)`: Returns the position of the $j$-th 1 in
  $B$. Requires `build_select1` to have been called if compiled
  with `-D selectstructure`; otherwise performs a full binary
  search. $O(\log n)$ without the select structure, $O(\log \log
  n)$ with it.
- `ull select0(B*, j)`: Same for bit 0.

## Compile-time flags summary

| Flag | Effect |
|---|---|
| `-D _nbits` | Use $w^2 / w$ chunk sizes |
| `-D _log` | Use $\log$-based chunk sizes |
| `-D _nbits512` | Use $512w / w$ chunk sizes |
| `-D selectstructure` | Enable select vector in `select0`/`select1` |

## Usage

### Rank

    bitVector B(64, 2.0);
    // ... fill B ...

    JacobsonRank R(&B);

    unsigned long long ones_up_to_100 = R.rank1(&B, 100);
    unsigned long long zeros_up_to_100 = R.rank0(&B, 100);

### Select without select structure

Without `-D selectstructure`, `select` performs a binary search
over the rank layers. No extra build step needed:

    // compiled without -D selectstructure
    JacobsonRank R(&B);
    unsigned long long pos = R.select1(&B, 42); // position of the 42nd 1

### Select with select structure

With `-D selectstructure`, need to call `build_select` before querying:

    // compiled with -D selectstructure
    JacobsonRank R(&B);
    R.build_select1(&B);

    unsigned long long pos1 = R.select1(&B, 42);


## Depends on

- [BitVector](Gonzalo-4-Bitvectors) — the underlying bitvector
- `<cmath>` — `ceil`, `log2`, `log`
- `<cstdlib>` — `malloc`, `free`
- `endian.h` — word size detection (`NBITS`, `TYPE`)

