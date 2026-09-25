# Types of Entropy

The most basic notion of entropy is that it is the minimum number of bits required by identifiers, called codes $C(n)$. One type of entropy, called **Shannon Entropy**, assumes there is a source $U$ with $u$ elements, each with known probabilities $P(u)$. Using codes of len $l(u)$ bits, we can assume the minimum possible average $C(u)$ len with:

- $H(Pr) = - ∑_{u ∈ U} Pr(u) log₂ 1/Pr(u)$

Considering $l(u) = log2P(u)$:

- $E[ℓ] = - ∑_{u ∈ U} P(u) ℓ(u)$

The **Empiric Entropy**, shares the same objective as the Shannon's, but it's aproximate algorithm based on observed facts (you dont know the real probabilities just yet). We use $P(u)$ as $frequency(u)$, where $n$ is the total number of cases/elements given by the source:

- $H = - ∑_{u ∈ U} P(u) log P(u)$

It works as a valid aproximation of the real entropy.

The **Worst Case Entropy** refers to the minimum number of bits required by codes to unambiguosly encode all of the $u$ codes that belong into the universe $U$.

- $WCE(|U|) = log₂(|U|)$

If all the codes have the same length, then this length has to be at least ceil(WCE) bits long. If they have different lengths, the longest ones still have ceil(WCE) bits.

# Codes

"The entropy tells us the minimum average code length we can achieve, and even suggests giving each symbol a code with length $log Pr(s)$ to reach that optimum. To obtain k'th-order entropy, we must use a different set of codes for each different previous context. However, in either case the entropy measure does not tell how to build a suitable set of codes."

An encoding is said unambiguos if, there is no relation between the prefixes of the given codes $C(u)$ of a set of elements $u ∈ U$.

    Ambiguos: C(u1) = 0, C(u2) = 1, C(u3) = 00.
	Example: 000 => u1u1u1, or u3u1, or u1u3
	Unambiguos: C(u1) = 0, C(u2) = 10, C(u3) = 11.

A example of a unambiguos code algorithm is the following:

- Initially consider the binary 0 to the power of the smallest length of word in the given set;
- For each number of ($l(k)$ - (number of digits of the present code)), appends a zero to the end of the current encoding;
- After each encoding, adds binary one, being the resulting code the base of the next step (previous line);

![Unambiguos Codes](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/Shannon-Codes.png)

(Example of unambiguos codes, where $l(un)$ = lenght and $C(un)$ = code)

Given a set of binary codes of lenght $l(uk)$ each, to craft a set of unique and unabiguos codes (prefix free) we can use the **Kraft-McMillan inequality,** so that is satisfies:

- $∑_{u ∈ U} 2^{-ℓ(u)} ≤ 1$

# Huffman Codes

The problem:

Imagine we want to encode a simple message like "hello world", using the traditional ASCII Binary Character Table, we would have something along the lines of:

```
01101000 01100101 01101100 01101100 01101111 (hello)
01110111 01101111 01110010 01101100 01100100 (world)
```

In this representation (im ignoring the ASCII code representation) each char uses 8 bits. But the matter is it dosent concern itself with the frequency of that symbol appearence. Take a closer look at the letter 'l', it appears 3 times, or has a weight of 3/10, that means "01101100" is repeated three times. Thats a unnecessary waste of bits!! That's when it gets redundant, causing a considerable drawback in performance.

![HT](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/HT-example.png)

In that context, the Huffman algorithm was created. This coding made by David A. Huffman is a lossless data compression algorithm that reduces the total number of bits required to represent text. It does so by assigning binary codes to the frequently used symbols, in order to create an optimal prefix code tree.

Initially, it is created a node for each distinct character, with a frequency value called weight, which correspondes to a singular tree T(i) for {i ∈ [0,n-1]}. The construction of the tree follow a bottom up priority queue (heap) with this array of tree roots as input and builds up the Huffman Tree (H.F.) as output. This  convertion into a binary tree takes $O(n log n)$ time.

![Visual HF](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/Figure-2.3.png)

(A visual example of H.F. build, extracted from figure-2.3 of Navarro's book)

The single H.T. resulting from the construction can be interpreted going left as the bit 0 and right as the bit 1. Then the path from the root to a leaf spells out the code $C(n)$ of that node(n). These paths need to be explicitly "translated" so that the original message can be decrypted.

Useful Media:

* [HF-algorithm](https://www.geeksforgeeks.org/dsa/huffman-coding-greedy-algo-3/)
* [HF-visual-algorithm](https://youtu.be/co4_ahEDCho)
* [HF-theory](https://itsfuad.medium.com/understanding-huffman-coding-an-efficient-compression-algorithm-1f0b6c2df88e)
* [ASCII-binary-table](http://sticksandstones.kstrom.com/appen.html)

# Operations

- `probalitities_frequency(string S)`: receives a string a create a heap according with string characters probalitities
- `HuffmanTree(string S)`: Builds the tree from a heap created from the String S
- `huffman_coding(BinaryTree::Node* root, map<char,BitVector*>& arr, BitVector *B)`: Instance and encode each tree node's bitvector
- `huffman_coding(BinaryTree::Node *root, map<char,string>& arr, string curr)`: encode string curr on each node's data
- `avarage_lenght_codes(vector<ULL> v1, vector<double> v2)`: returns average number of bits 
- `minimum_length_codes(vector<ULL> v1)`: returns the minimum possible average code length
- `worst_case_entropy(double setSize)`: returns the minimum quantity of bits necessary to every node has a unique code

# Usage

You can can build a Huffman Tree from a string, instantiating the structure.

## Building a Huffman Tree from a string
You instantiate a Huffman Tree structure directly with an arbitrary string. The constructor is going to create a heap probabilities frequency and, based on it, Huffman Tree will receive each node according to its priority on queue.

```cpp
#include "huffman.hpp"

string S;
\\S can be whatever string you want
HuffmanTree tree(S)
```

## Huffman coding
You encode the nodes on Huffman Tree with `huffman_coding`, you create a map to know the code of each characters in the input string

```cpp
map<char, string> codes;
tree.huffman_coding(tree.getRoot(), codes, "");

for (auto const& kv : codes) {
        cout << kv.first << " - " << kv.second << endl;
    }
```

## Operations
There are some maps and vectors useful to execute Huffman Tree operations:

```cpp
map<char, string> freq;
for (char c: S) freq[c] += 1.0;

vector<unsigned long long> lens;
vector<double> probs;
for (auto& kv : freq) {
        kv.second /= size;
        lens.push_back(codes[kv.first].size());
        probs.push_back(kv.second);
    }

tree.average_length_codes(lens, prob);
tree.minimum_average_code_length(probs);
tree.worst_case_entropy((double)lens.size());
```

# Depends on

- [BitVector](Gonzalo-2-Entropy-and-Enconding) — the underlying Huffman and Entropy
- `<cmath>` - `log2`
- `<string>` - `size`, `insert`
- `<queue>` - `priority_queue`, `push`, `pop`, `top`
- `<vector>` - `size`
- `<map>` - `map<char, BitVector*>`, `map<char, BitVector*>`
- `<set>` - 