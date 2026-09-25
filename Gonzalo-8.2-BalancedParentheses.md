A balanced sequence of parentheses is a bitvector `B` where the bit 1 is
interpreted as an opening parenthesis, `(`, and the bit 0 is interpreted as a
closing parenthesis, `)`. A balanced sequence satisfies the following:


- The sequence length `n` is even, and `B` is formed by $n/2$ matching pairs of
  paretheses: an opening parenthesis at `B[i]` associated with a colsing
  parenthesis `B[j]`, for some `j > i`. Every such matching pair defines a
  segment `B[i,j]`.

- Any two segments either are disjoint or one is contained in the other. Thus no
  two segments overlap, and their containement relation defines a hierarchy

We can represent an ordinal tree `T` of `n` nodes as a balanced sequence of
parentheses (BP) `B[0, 2n - 1]`. The key property of the BP representation is
that any subtree of `T` is mapped to a contiguos region in the bitvector `B` as
follows.

# Construction
We transverse the tree in depth-first search order. When we arrive at a node for
the first time, we append an opening parenthesis to B, whose position will
become the identifier of the node. When we finally leave the subtree o f a node,
we append a closing parenthesis to `B`.


## Example
take this tree as example:

<img  alt="image" src="https://github.com/user-attachments/assets/318e4488-cb0d-4d0f-98c6-5f18159b2d4e" />


To build the BP representation, we start with an empty bitvector $B$ and perform
a DFS traversal:

- Node 1 (Root): Visited for the first time $\rightarrow$ append 1.

- Node 2: Visited $\rightarrow$ append 1.

- Node 3: Visited $\rightarrow$ append 1.

- Node 3 has no children, so its subtree ends $\rightarrow$ append 0.

- Node 4: Visited $\rightarrow$ append 1. Subtree ends $\rightarrow$ append 0.

- Back to Node 2: All children of Node 2 are visited, so its subtree ends $\rightarrow$ append 0.

- The process continues for the subtrees of Node 5 and Node 20.

- Back to Node 1: All subtrees finished $\rightarrow$ append 0.


- Parentheses: `((()())((((()()()))())((()(())()())))())`
- Bitvector representation = `1110100111110101000100111011001010000100`


Since a node is identified by the position of its opening parenthesis, the
first nodes of this example are:

| Node (preorder) | 1 (root) | 2 | 3 | 4 | 5 | 20 |
|-----------------|----------|---|---|---|---|----|
| Position in `B` | 0        | 1 | 2 | 4 | 7 | 37 |
| Closing at      | 39       | 6 | 3 | 5 | 36 | 38 |

Note how the subtree of Node 5 is exactly the segment `B[7,36]`.

# Implementation
The `ParenthesesTree` class wraps a `BitVector` to expose topological tree
queries. All node identifiers correspond to the 0-indexed position of their
opening parenthesis (bit 1) in the bitvector.


## Conventions

- **Nodes are bit positions**, not `0..n-1` integer IDs. Use `nodemap` and
  `nodeselect` to convert between positions and preorder numbers.
- **"Not found" is `-1`**. Since the return types are unsigned, `-1` is
  `SIZE_MAX` for `size_t` and `ULLONG_MAX` for `unsigned long long`.
- **`isancestor` is strict**: a node is not an ancestor of itself.
- **`excess(i)` is exclusive**, that is, the excess just *before* position `i`.
  For an opening parenthesis `v`, `excess(v)` is therefore the depth of `v`.


## Supported Operations

### Excess and search primitives
The navigation operations are built on top of these. These functions are
private.

- `unsigned long long excess(size_t i)`: Number of opening minus closing
  parentheses in `B[0..i-1]`. Undefined behavior if `i` is out of bounds or the
  bitvector is not a BP.
- `bool is_bp()`: Returns true if the bitvector is a valid balanced sequence
  (non-empty, even length, starts with 1, ends with 0, and no prefix has more
  closing than opening parentheses).
- `unsigned long long forward_search(size_t i, unsigned long long d)`: Returns
  the smallest `j > i` such that `excess(j) == excess(i) + d`, or 0 if none.
- `unsigned long long backward_search(size_t i, unsigned long long d)`: Returns
  the greatest `j < i` such that `excess(j) == excess(i) + d`, or 0 if none.
- `unsigned long long close(unsigned long long i)`: Position of the closing
  parenthesis that matches the opening one at `i`. Computed as
  `forward_search(i, 0) - 1`.
- `unsigned long long open(unsigned long long i)`: Position of the opening
  parenthesis that matches the closing one at `i`. Computed as
  `backward_search(i, -1)`.
- `unsigned long long enclose(unsigned long long i)`: Position of the opening
  parenthesis of the tightest segment that strictly contains position `i`.
  For a node, this is its parent.

### Navigation

- `size_t root()`: Returns 0. Our implementation is 0-indexed.
- `size_t fchild(size_t v)`: Returns the first child of node `v`, or `-1` if `v`
  is a leaf.
- `size_t lchild(size_t v)`: Returns the last child of node `v`, or `-1` if `v`
  is a leaf.
- `size_t child(size_t v, unsigned long long t)`: Returns the `t`-th child of
  node `v` (1-indexed), or `-1` if `v` has fewer than `t` children.
- `size_t nsibling(size_t v)`: Returns the next sibling of node `v`, or `-1` if
  `v` is the last child.
- `size_t psibling(size_t v)`: Returns the previous sibling of node `v`, or `-1`
  if `v` is the first child.
- `size_t parent(size_t v)`: Returns the parent of node `v`, or `-1` for the
  root.
- `bool isleaf(size_t v)`: Returns true if node `v` is a leaf, false otherwise.
- `bool isancestor(size_t u, size_t v)`: Returns true if `u` is a strict
  ancestor of `v`.
- `size_t levelancestor(size_t v, unsigned long long d)`: Returns the ancestor
  of `v` that is `d` levels above it (`d = 0` returns `v`), or `-1` if the tree
  is not that deep.
- `size_t lca(size_t u, size_t v)`: Returns the lowest common ancestor of `u`
  and `v`.

### Node information

- `unsigned long long children(size_t v)`: Returns the number of children of
  node `v`.
- `unsigned long long childrank(size_t v)`: If `v` is the $i$-th child of its
  parent, returns $i$ (1-indexed). Returns `-1` for the root.
- `size_t subtree(size_t v)`: Returns the number of nodes in the subtree of `v`,
  counting `v` itself.
- `unsigned long long depth(size_t v)`: Returns the number of edges between the
  root and `v`.
- `unsigned long long height(size_t v)`: Returns the number of edges in the
  longest downward path from `v` to a leaf, that is, the depth of the deepest
  node in the subtree of `v` minus the depth of `v`.
- `size_t deepestnode(size_t v)`: Returns the first (leftmost) deepest node in
  the subtree of `v`.
- `size_t rMq_naive(size_t i, size_t j)`: Range maximum query on the excess. It
  computes `M`, the maximum of `excess` in `B[i,j]`, and then scans forward for
  the first position where that excess is reached. Used by `deepestnode`.

### Node orderings

- `unsigned long long nodemap(size_t v)`: Maps node `v` (a bit position) to its
  identifier, its rank among all nodes in preorder.
- `size_t nodeselect(unsigned long long i)`: Inverse of `nodemap`. Returns the
  node `v` whose identifier is `i`.
- `unsigned long long preorder(size_t v)`: Returns the preorder rank of `v`,
  i.e., how many opening parentheses appear up to `v`.
- `size_t preorderselect(unsigned long long i)`: Returns the node whose preorder
  rank is `i`.
- `unsigned long long postorder(size_t v)`: Returns the postorder rank of `v`,
  i.e., how many closing parentheses appear up to `close(v)`.
- `size_t postorderselect(unsigned long long i)`: Returns the node whose
  postorder rank is `i`.

### Leaves
A leaf is an opening parenthesis immediately followed by a closing one, so
leaves are the occurrences of the pattern `10` in `B`.

- `unsigned long long rank10(size_t i)`: Number of `10` patterns that end before
  position `i`. Returns `-1` if the bitvector is not a BP or `i` is out of
  bounds.
- `size_t select10(unsigned long long i)`: Position of the `1` of the `i`-th
  `10` pattern (1-indexed), or `-1` if there is none.
- `unsigned long long leafrank(size_t v)`: Number of leaves before `v`, plus 1.
  If `v` is a leaf, this is its rank among the leaves.
- `unsigned long long leafnum(size_t v)`: Number of leaves in the subtree of
  `v`.
- `size_t leafselect(unsigned long long i)`: Returns the `i`-th leaf
  (1-indexed).

### Utilities

- `BitVector& getBv()`: Returns a reference to the underlying bitvector.

## Usage
You can build a BP structure from various sources, including uncompressed
general/binary trees, an already built bitvector, or directly from serialized
strings.

### Building a BP from a General Tree
You can instantiate a BP structure directly from a general tree. The constructor
handles the DFS traversal and the bitvector population automatically.

```cpp
Gtree tree;
// ... populate tree ...

ParenthesesTree pt_gtree(tree);
```

> Note: the constructor receives the tree **by value**, so the whole tree is
> copied.


### Building a BP from a Binary Tree
Binary trees are traversed in the same way, visiting the left subtree before the
right one. Both children become plain children of their parent, so a node with
only a left child and a node with only a right child produce the same sequence.
If that distinction matters, insert dummy leaf nodes before building.

```cpp
BinaryTree btree;
// ... populate binary tree ...

ParenthesesTree pt_btree(btree);
```


### Building a BP from a BitVector
If you already have the sequence as a bitvector (for example, loaded from disk),
you can build the structure directly from it. The bitvector is copied and **is
not validated**; call `is_bp()` if you are not sure about its origin.

```cpp
BitVector B;
// 1 = '(' and 0 = ')'
B.append1(); B.append1(); B.append0(); B.append0();   // (())

ParenthesesTree pt_bv(B);

if (!pt_bv.is_bp()) {
    // do not query this instance
}
```


### Building a BP from a String
The string is read character by character: `(` appends a 1, `)` appends a 0, and
any other character is silently ignored. The string is not validated either. Can
be very useful for tesing.

```cpp
std::string seq = "((()())((((()()()))())((()(())()())))())";
ParenthesesTree pt_str(seq);
```


### Querying
Using the tree built from the example string above:

```cpp
ParenthesesTree pt(seq);

size_t r = pt.root();          // 0
size_t a = pt.fchild(r);       // 1  (Node 2)
size_t b = pt.nsibling(a);     // 7  (Node 5)
size_t c = pt.nsibling(b);     // 37 (Node 20)
size_t d = pt.nsibling(c);     // -1, Node 20 is the last child

pt.close(b);                   // 36, the subtree of Node 5 is B[7,36]
pt.subtree(b);                 // 15 nodes
pt.parent(b);                  // 0
pt.children(r);                // 3
pt.child(r, 2);                // 7, the 2nd child of the root
pt.childrank(b);               // 2
pt.lchild(r);                  // 37
pt.isleaf(2);                  // true
pt.isancestor(b, 9);           // true
pt.levelancestor(4, 2);        // 0, two levels above Node 4 is the root
```

# Safety, Edge Cases, and Undefined Behavior (UB)

## Construction and Initialization

- **Invalid sequences**: `ParenthesesTree(string)` and `ParenthesesTree(BitVector&)`
  do not validate their input. An unbalanced sequence is accepted silently, and
  every query on it is undefined. Use `is_bp()` to check.

- **Empty trees**: If a `Gtree` or `BinaryTree` with a `nullptr` root is passed,
  the resulting bitvector is completely empty (unlike LOUDS, there is no dummy
  prefix). `is_bp()` returns false, and any other query on it reads out of
  bounds.

- **Forests**: `is_bp()` only checks that the sequence is balanced. A sequence
  like `()()` is balanced but has two roots, and the navigation operations assume
  a single root that encloses the whole sequence. Wrap forests in a common root
  before building.


## Node Navigation and Out-of-Bounds Queries
The parameter `v` in topological queries represents a *bit index* in the
underlying bitvector, not a `0..n-1` node number.

- **No bounds checking**: queries do not check `v < B.size()`. Passing an index
  past the end is UB and will likely crash via `BitVector::operator[]`.

- **Closing parentheses are not nodes**: `v` must point to an opening parenthesis
  (a `1`). Passing a position that holds a `0` is logically invalid. Some
  functions happen to return a value anyway (for example, `parent` on a closing
  parenthesis returns its matching opening parenthesis), but do not rely on it.
  Always pass node indices produced by other `ParenthesesTree` methods.

- **Not found vs. position 0**: `forward_search` and `backward_search` return 0
  when nothing is found, but 0 is also a valid position (the root). Do not use
  the return value of these two primitives to detect failure. `close` and `open`
  are only meaningful for valid parentheses.


## Root Edge Cases

- `parent(root())`, `childrank(root())` and `depth`-style queries that would
  leave the tree return `-1`.

- `nsibling(root())` and `psibling(root())` are logically invalid, since the root
  has no siblings. `nsibling(root())` reads `B[close(root()) + 1]`, which is one
  position past the end of the bitvector, so it is UB.

- `deepestnode`/`rMq_naive` must not be called with `i = 0` (and so
  `deepestnode(root())` and `height(root())` are unsafe): the internal scan
  starts at `i - 1`, which underflows.


## Return Values Are Unsigned
Every "not found" is `-1` stored in an unsigned type, so comparing the result
against `-1` works, but arithmetic on it does not. Always test the result before
using it as an index:

```cpp
size_t p = pt.parent(v);
if (p != (size_t)-1) {
    // safe to use p
}
```
