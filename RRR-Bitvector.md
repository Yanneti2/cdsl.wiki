## Theory

The RRR structure, introduced by Raman, Raman and Satti (2007), is a compressed bitvector that
supports rank and select queries while using space close to the information-theoretic minimum.

A plain bitvector of $n$ bits takes $n$ bits of space regardless of its content. If the bitvector
has $m$ ones, the minimum number of bits needed to represent it is $\log_2\binom{n}{m}$. RRR
achieves space usage close to this bound while keeping queries fast.

### Block decomposition

RRR divides $B[0,n-1]$ into blocks of $b$ bits each. Every block is described by two values:

- its **class** $c$: the number of 1s in the block, an integer in $[0,b]$;
- its **offset** $r$: the rank of the block's bit pattern among all patterns of the same class,
  stored using $\lceil \log_2 \binom{b}{c} \rceil$ bits.

This encoding is compact because patterns with many or few 1s have small offsets and need few bits,
while patterns near half density need more bits but are also fewer in practice for skewed inputs.


A precomputed table maps every $(class, offset)$ pair back to the original bit pattern of $b$ bits.
Decoding a block during a query is therefore a single table lookup.


<img width="2372" height="853" alt="svgviewer-output (1)" src="https://github.com/user-attachments/assets/bf3726ea-08b4-468f-b977-fbb9afe0e4a8" />


### Superblocks

Blocks are grouped into **superblocks**. For each superblock the structure stores the cumulative
number of 1s up to its beginning. This allows $rank$ queries to jump to the right superblock,
scan a few blocks, then decode one partial block.

<!-- DIAGRAM: two-level index — superblocks pointing into the class and offset arrays, with arrows
     showing how rank(i) navigates the levels -->


### Complexity

| Operation    | Time                | Space                             |
|--------------|---------------------|-----------------------------------|
| `rank1(i)`   | $O(b)$              | —                                 |
| `select1(j)` | $O(n/b)$ worst case | —                                 |
| Total space  | —                   | $\log_2\binom{n}{m} + o(n)$ bits |

---

## Implementations

This project contains two RRR implementations with different design goals.

### GPT Original (`bitvectorRRR`)

Located in `src/GPT-originals/` and `include/GPT-originals/bitvectorRRR.h`. Written by Professor
Guilherme P. Telles.

The block size $b$ and superblock size $s$ are chosen automatically from $n$:

```cpp
bsize = ceil(log2(n) / 2);   // block size in bits
ssize = floor(log2(n));       // number of blocks per superblock
```

The offsets are stored in a compact bitsequence and the classes in a
uvector, both from the GPT originals library. The lookup table rows are also
stored as `uvector`s, making the whole structure fully compressed at the word level.

#### Construction

The GPT original is built directly from scratch: you allocate it for $n$ bits, fill it using
`set0`/`set1`, then call `preprocess()` to replace the raw array with the compressed structures.

```cpp
bitvectorRRR* B = new bitvectorRRR(n);

B->set1();       // optional: set all bits to 1
B->set0(i);      // set bit i to 0
B->set1(i);      // set bit i to 1

B->preprocess(); // build compressed structures — must be called before any query
```

> **Note:** after `preprocess()` the raw bit array is consumed and replaced. Calling `set0`,
> `set1`, or the single-bit `get` on a preprocessed instance will produce incorrect results.

#### Queries

```cpp
uint64_t r = B->rank1(i);   // number of 1s in B[0..i]
uint64_t s = B->select1(j); // position of the j-th 1 (1-indexed)
unsigned a = B->access(i);  // value of bit i
```

> **Note:** `rank0` and `select0` are not implemented in this version.

#### Internal arrays

| Array   | Type          | Content                                                         |
|---------|---------------|-----------------------------------------------------------------|
| `C`     | `uvector`     | class (popcount) of each block                                  |
| `R`     | `bitsequence` | concatenated offsets of all blocks, variable-width packed       |
| `T[k]`  | `uvector*`    | lookup table row for class $k$: all $b$-bit patterns with $k$ ones |
| `Tbits` | `uvector`     | number of bits used to store offsets for each class             |
| `SBsum` | `uvector`     | cumulative 1-count at the start of each superblock              |
| `SBidx` | `uvector`     | starting position in `R` for each superblock                    |

<!-- DIAGRAM: memory layout of GPT original — C and R as packed arrays, T as a 2D table,
     SBsum/SBidx as parallel arrays, and how a rank(i) call walks through them -->

#### Full example

```cpp
int n = 256;
bitvectorRRR* B = new bitvectorRRR(n);

for (int i = 0; i < n; i++)
    if (i % 3 == 0) B->set1(i);

B->preprocess();

uint64_t r = B->rank1(99);  // how many multiples of 3 are in [0, 99]
uint64_t s = B->select1(5); // position of the 5th multiple of 3
unsigned a = B->access(30); // 1, since 30 is a multiple of 3

delete B;
```

---

### Main Implementation (`RRR`)

Located in `src/RRR.cpp` and `include/RRR.h`. This implementation is built on top of the
project's own [bitVector](Gonzalo-4-Bitvectors), takes an already-populated bitvector as input, and
supports both `rank0`/`select0` and `rank1`/`select1` natively.

The block and sub-block sizes are also derived from $n$, but the scheme is different. The
bitvector is divided into **blocks**, and each block is further subdivided into smaller units
called **K-blocks** of $K_{size}$ bits:

```
K_size      = ceil(log2(n)) / 2
block_size  = K_size * floor(log2(n))
K_per_block = block_size / K_size
```

<!-- DIAGRAM: two-level subdivision — show B split into blocks, each block split into K-blocks,
     with K[] and offsets[] arrays running in parallel underneath -->

For each K-block the structure stores:

- `K[i]`: the popcount (class) of the $i$-th K-block, as a `uint16_t`;
- `offsets[i]`: the rank of the K-block's pattern within its class, as a `uint16_t`.

For each block the structure stores:

- `partial_ranks[b]`: the cumulative number of 1s before block $b$.

The lookup table is a `vector<vector<TYPE>>` where `lookuptable[c]` holds all $K_{size}$-bit
patterns that have exactly $c$ ones, in enumeration order. Decoding K-block $i$ is then:

```
lookuptable[K[i]][offsets[i]]  →  original K_size-bit pattern
```

#### Construction

Unlike the GPT original, this implementation receives an already-built [bitVector](Gonzalo-4-Bitvectors)
and compresses it on construction. There is no separate preprocessing step.

```cpp
bitVector B(64, 2.0);
// ... fill B with append0/append1 ...

RRR* rrr = new RRR(&B);
```

#### Queries

```cpp
unsigned long long r1 = rrr->rank1(i); // number of 1s in B[0..i]
unsigned long long r0 = rrr->rank0(i); // number of 0s in B[0..i]

unsigned long long s1 = rrr->select1(&B, j); // position of the j-th 1
unsigned long long s0 = rrr->select0(&B, j); // position of the j-th 0
```

> **Note:** `select0` and `select1` require the original [bitVector](Gonzalo-4-Bitvectors) to be passed
> as an argument. Keep it alive for as long as you need to run select queries.

#### Internal arrays

| Field           | Type                   | Content                                               |
|-----------------|------------------------|-------------------------------------------------------|
| `K`             | `uint16_t*`            | popcount of each K-block                              |
| `offsets`       | `uint16_t*`            | offset of each K-block within its class               |
| `partial_ranks` | `unsigned long long*`  | cumulative 1-count at the start of each block         |
| `lookuptable`   | `vector<vector<TYPE>>` | `lookuptable[c]` = all K-size patterns with $c$ ones  |

<!-- DIAGRAM: memory layout of student RRR — K[] and offsets[] as flat arrays segmented into
     blocks, partial_ranks[] as a coarser array, and lookuptable as a ragged 2D structure -->

#### Full example

```cpp
bitVector B(64, 2.0);
for (int i = 0; i < 256; i++)
    if (i % 3 == 0) B.append1();
    else B.append0();

RRR* rrr = new RRR(&B);

unsigned long long r = rrr->rank1(99);      // how many multiples of 3 are in [0, 99]
unsigned long long s = rrr->select1(&B, 5); // position of the 5th multiple of 3
unsigned long long z = rrr->rank0(99);      // how many non-multiples of 3 are in [0, 99]

delete rrr;
```

---

## Comparing the implementations

| Feature                        | GPT Original (`bitvectorRRR`) | Student (`RRR`)               |
|--------------------------------|-------------------------------|-------------------------------|
| Input                          | Built in-place                | Receives a `bitVector*`       |
| Preprocessing step             | Explicit `preprocess()`       | Done in constructor           |
| Raw array after build          | Consumed                      | Original `bitVector` kept     |
| `rank0` / `select0`            | ✗                             | ✓                             |
| Offset storage                 | Variable-width `bitsequence`  | Fixed `uint16_t` array        |
| Class storage                  | `uvector` (packed)            | `uint16_t` array              |
| Lookup table storage           | Array of `uvector`            | `vector<vector<TYPE>>`        |
| Use as correctness baseline    | ✓                             | —                             |

The GPT original is more space-efficient at the bit level because it uses variable-width packed
storage for offsets and classes. The main implementation trades some of that compression for
simplicity and full `rank`/`select` support in both directions, and integrates naturally with the
project's own [bitVector](Gonzalo-4-Bitvectors).


<!-- TODO: space usage comparison for a bitvector of density 0.5 vs 0.1 (bar chart showing
     raw bitvector, GPT RRR, and student RRR side by side) -->

---

## References

- Rajeev Raman, Venkatesh Raman, Srinivasa Rao Satti. *Succinct Indexable Dictionaries with
  Applications to Encoding k-ary Trees, Prefix Sums and Multisets.* ACM Transactions on
  Algorithms, 3, 2007.
- Gonzalo Navarro. *Compact Data Structures — A Practical Approach.* Cambridge University Press,
  2016.