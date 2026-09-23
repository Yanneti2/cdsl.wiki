Level-Order Unary Degree Sequence (LOUDS) is a compact static ordinal tree
representation. It allows navigating a tree of $n$ nodes in $O(1)$ time per
operation using just $2n + o(n)$ bits, leveraging a plain bitvector alongside
rank and select operations.


# Construction
Every LOUDS starts with `10` (to avoid some border cases), then for each tree
level starting by the root, we iterate over the nodes from left to right and
append the node description, a sequence made of `c` ones, where `c` is the
number of children followed by one 0.


## Example
take this tree as example:

<img  alt="image" src="https://github.com/user-attachments/assets/cdd82885-0d20-4870-a720-07cebfd1482d" />

To build the LOUDS representation of it, we start with a bitvector `B = 10`.

In the first level we only have one node, the root. It have 3 children, so we
will append 3 ones, representing each one of the root children, followed by one
zero, that indicates the node description has ended. 


- Level 0: `B = 101110`

In the next level, we start with Node 2, which has two children (5 and 6). So we
will append two ones followed by one zero. Node 3 also has two children (7 and
8), so it will be 2 ones followed by one zero. Node 4 has no children, so we
will only append one zero. After that, we will have:

- Level 1: `B = 1011101101100`

And the process follows for the next levels. In the end we will have:


- `B = 10111011011000011010100111101110010000000`


> Note: The final bitvector string above completes the leaves from the tree diagram. Each leaf has 0 children, contributing a single 0 to the sequence.


# Implementation
## Supported Operations

- `size_t root()`: Return 2 // Our implementation is 0-indexed
- `size_t fchild(size_t v)`: Returns the index of the first child of node `v`.
- `size_t lchild(size_t v)`: Returns the index of the last child of node `v`.
- `size_t nsibling(size_t v)`: Returns the index of the next sibling of node `v`.
- `size_t psibling(size_t v)`: Returns the index of the previous sibling of node `v`.
- `size_t parent(size_t v)`: Returns the index of the parent of node `v`.
- `bool isleaf(size_t v)`: Returns true if node `v` has no children. Else
  otherwise
- `unsigned long long nodemap(size_t v)`: Maps a node index to its starting position in the bitvector.
- `unsigned long long nodeselect(unsigned long long i)`: Returns the index of the $i$-th node in a level-order traversal.
- `unsigned long long children(size_t v)`: Returns the total number of children of node `v`.
- `size_t child(size_t v, unsigned long long t)`: Returns the index of the $t$-th child of node v (0-indexed).
- `unsigned long long childrank(size_t v)`: Returns the rank of node v among its siblings (e.g., returns 0 if it is the first child).



## Usage

### Building a louds from a General Tree
You can instantiate a LOUDS structure directly from a dynamically allocated
general tree. The constructor handles the level-order traversal and bitvector
population automatically.

```cpp
GTree* tree = new GeneralTree();
// ... populate tree ...

// Build LOUDS representation
LOUDS* louds_tree = new LOUDS(tree);

// Navigate using LOUDS O(1) operations
size_t r = louds_tree->root();
size_t first = louds_tree->fchild(r);

if (!louds_tree->isleaf(first)) {
    size_t grandchild = louds_tree->fchild(first);
}

delete louds_tree;
delete tree;
```



### Building a louds from a Binary Tree
Binary trees can be represented using LOUDS, though standard LOUDS does not
distinguish between a "left child only" and a "right child only". If strict
left/right distinction is needed, the binary tree structure should insert dummy
leaf nodes during construction.

```cpp
BinaryTree* btree = new BinaryTree();
// ... populate binary tree ...

// Convert to LOUDS
LOUDS* louds_btree = new LOUDS(btree);

// Check total children of the root
unsigned long long c_count = louds_btree->children(louds_btree->root());
```


### Building a louds from a String
You can also construct a LOUDS structure by manually supplying the
pre-calculated bit pattern as a string of 1s and 0s. This is particularly useful
for loading serialized compact data structures from disk or testing predefined
topologies.

```cpp
// The string maps exactly to the level-order degree sequence
std::string seq = "10111011011000000";

// Build LOUDS directly from the degree sequence
LOUDS* louds_str = new LOUDS(seq);

// Verify structure
bool leaf = louds_str->isleaf(10); // Check if node at index 10 is a leaf
size_t p = louds_str->parent(10);  // Find its parent

delete louds_str;
```


# Safety, Edge Cases, and Undefined Behavior (UB)

## Construction and Initialization

- Invalid String Initialization: If you instantiate `LOUDS(std::string s)` and `s`
  fails the internal `is_louds(s)` validation, the internal bitvector will remain
  completely empty. Any subsequent topological queries (e.g., `root()`, `fchild()`)
  on this empty object will result in an immediate out-of-bounds crash.


- Empty Trees: If a `Gtree*` or `BinaryTree*` is passed with a `nullptr` root, the
  constructor safely aborts, but the resulting LOUDS bitvector will only contain
  the dummy prefix `10`.


- Dangling Pointers: The constructors do not check for dangling or invalid tree
  pointers. Passing uninitialized memory to the constructor is standard C++ UB.


## Node Navigation and Out-of-Bounds Queries
The parameter `v` in topological queries (like `fchild(v)`, `parent(v)`) *represents a bit index* in the underlying bitvector, *not a 0..N integer ID*.


- No Bounds Checking: For performance, queries do not check if v >= B.size().
  Passing a bit index larger than the allocated bitvector is strict UB and will
  likely segfault via the underlying `BitVector::operator[]`.


- Invalid Node Indices: Passing a bit index `v` that points to a `0` (which
  represents a node-description terminator) instead of a `1` (which represents an
  actual node) is logically invalid. While some functions (like `fchild`)
  explicitly check `if (!T[v]) return -1;` (which underflows to `SIZE_MAX` since the
  return type is `size_t`), relying on this behavior is unsafe. Always pass valid
  node indices generated by other LOUDS methods.



## Root Edge Cases
    - Calling `parent(root())` (or passing `v <= 2`) explicitly returns 0. Index 0
      is part of the dummy prefix `10`. Attempting to treat 0 as a standard node
      and querying its parent or siblings is UB.


    - Attempting to find the sibling of the root node is logically invalid and results in UB.

