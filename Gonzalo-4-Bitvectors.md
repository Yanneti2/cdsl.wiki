# Description
A bitvector is a compact data type implemented using a bit array $B[1,n]$ that supports $\text{access}(B,i)$, $rank_v(B,i)$, and $select_v(B,i)$ operations. It is fundamental in the implementation of other compact data structures. Our implementation supports all basic operations, rank/select via an integrated Jacobson index, and several other useful utilities.

> Note: Our bitvector is implemented as a class, so there is no need to pass the bitvector as argument.

## Operations

### Basic
- `B[i]`: Returns the bit B[i], for any $1 \le i \le n$.
- `void append0()`: Appends a 0 at the end of the bitvector. Reallocates if needed.
- `void append1()`: Appends a 1 at the end of the bitvector. Reallocates if needed.
- `void set0(i)`: Sets B[i] to 0. Behavior is undefined if $i > n-1$.
- `void set1(i)`: Sets B[i] to 1. Behavior is undefined if $i > n-1$.
- `void extend(B*)`: Appends all bits of bitvector B at the end. Reallocates if needed.
- `bitVector* slice(i, k)`: Returns a new bitvector with the k bits starting at position i. Throws `std::out_of_range` if $i + k > n$.
- `void put(B*, i)`: Inserts bitvector B at position i, shifting the remaining bits forward.
- `bool operator==(B)`: Returns true if both bitvectors have the same length and bits.
- `size_t size()`: Returns the number of bits in the bitvector (logical length).
- `size_t cap()`: Returns the number of words currently allocated.

### Rank & Select
Rank and select are built into the bitvector via an integrated [JacobsonRank](Jacobson-5-Techniques-of-abstract-optimization) index. You must call `JacobsonRank_build()` before using any rank or select operation.

- `void JacobsonRank_build()`: Builds the internal JacobsonRank rank/select index. Must be called before `rank0`, `rank1`, `select0`, or `select1`.
- `unsigned long long rank1(i)`: Returns the number of 1s in $B[0..i]$.
- `unsigned long long rank0(i)`: Returns the number of 0s in $B[0..i]$.
- `unsigned long long select1(i)`: Returns the position of the $i$-th 1 in B.
- `unsigned long long select0(i)`: Returns the position of the $i$-th 0 in B.
- `void build_select1()`: Builds an auxiliary structure to speed up `select1`. Optional, but recommended for workloads with many select queries.
- `void build_select0()`: Same as above for `select0`. See [JacobsonRank](Jacobson-5-Techniques-of-abstract-optimization) for details.

## Usage

### Construction
The constructor takes an initial capacity (in bits) and a growth ratio used when reallocating:
    bitVector B(64, 2.0);
A growth ratio of `2.0` doubles the allocated memory on each reallocation. Use `1.5` for more conservative growth.

### Building a bitvector
```cpp
for (int i = 0; i < n; i++) {
    if (condition)
        B.append1();
    else
        B.append0();
}
```
### Accessing bits
Bits are accessed via the `[]` operator:
```cpp
int bit = B[i]; // returns 0 or 1
```
### Rank & Select
Build the [Jacobson](Jacobson-5-Techniques-of-abstract-optimization) index after populating the bitvector, then query freely:
```cpp
B.JacobsonRank_build();

unsigned long long r = B.rank1(42); // number of 1s in B[0..42]
unsigned long long s = B.select1(7); // position of the 7th 1
```
For workloads with many select queries, building the auxiliary select structure significantly reduces query time (see [Benchmarks](Benchmarks) for comparative benchmark results):
```cpp
B.build_select1();
B.build_select0();
```
### Slicing
`slice(i, k)` returns a new heap-allocated bitvector:

```cpp
bitVector* sub = B.slice(10, 32); // 32 bits starting at position 10
                                  // ... use sub ...
delete sub;
```
### Concatenation
`extend` appends another bitvector in-place:
```cpp
bitVector A(64, 2.0);
bitVector B(64, 2.0);
// ... fill A and B ...
A.extend(&B); // A now contains A followed by B
```
### Insertion
`put` inserts a bitvector at a given position, shifting bits to the right:
```cpp
bitVector ins(8, 1.5);
ins.append1(); ins.append1(); ins.append0(); ins.append1();
B.put(&ins, 4); // insert ins at position 4 of B
```
