# Description
A bitvector is a compact data type implemented using a bit array $B[1,n]$ that support acess$(B,i)$, $rank_v(B,i)$` and `$select_v(B,i)` operations. Its fundamental in the implementation of another compact data structures. Our implementation does have support for all the basic operations and some other useful ones

> Note: Our bitvector is implemented as a class, so there is no need to pass the bitvector as argument.


## Operations

- `B[i]`: returns the bit B[i], for any $1 \le i \le n$.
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

> Note: `rank` and `select` are not part of the bitvector itself (see [JacobsonRank](JacobsonRank.md)).


## Usage

### Construction

The constructor takes an initial capacity (in bits) and a growth ratio used when reallocating:

    bitVector B(64, 2.0);

A growth ratio of `2.0` doubles the allocated memory on each reallocation. Use `1.5` for more conservative growth.

### Building a bitvector

    for (int i = 0; i < n; i++) {
        if (condition)
            B.append1();
        else
            B.append0();
    }

### Accessing bits

Bits are accessed via the `[]` operator:

    int bit = B[i]; // returns 0 or 1

### Slicing

`slice(i, k)` returns a new heap-allocated bitvector:

    bitVector* sub = B.slice(10, 32); // 32 bits starting at position 10
    // ... use sub ...
    delete sub;

### Concatenation

`extend` appends another bitvector in-place:

    bitVector A(64, 2.0);
    bitVector B(64, 2.0);
    // ... fill A and B ...
    A.extend(&B); // A now contains A followed by B

### Insertion

`put` inserts a bitvector at a given position, shifting bits to the right:

    bitVector ins(8, 1.5);
    ins.append1(); ins.append1(); ins.append0(); ins.append1();
    B.put(&ins, 4); // insert ins at position 4 of B
