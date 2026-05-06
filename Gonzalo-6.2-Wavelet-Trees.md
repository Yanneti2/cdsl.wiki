Wavelet Trees are a particional hierarchical way of representing an alphabet.

Ps: In this study, we considered the alphabet as all the printable char in the ASCII table.

# Construction

Its important to state, initially, that each Wavelet Tree's node $wtNode$ holds onto a left child pointer $l$, right child pointer $r$ and a dad pointer $d$ besides a bitVector* $freq$ and an array $alpha$. This last element, before everything else, is populated as we take a string $original$ we want to operate in and append its unique symbols into $alpha$, this array's length will be useful for later operations.

We then divide $original's$ symbols into two equal parts, [1,ceil($original$.size()/2) and [ceil($original$.size()/2) + 1, $original$.size()] and create a bitVector $B$ ($freq$) where B[i] == 0, if its symbol belongs to the first half of $alpha$ char's, else B[i] == 1. Such that this division and the followed $alpha's$ recalculation happen's recursively. Finally, we have ourselves a WaveletTree* $wt$. 

![WT-construction Example](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/wt-construction.png)

(Example of a Wavelet String with $original$ = "mississippi")

Important points to reiterate:

- The WaveletTree class hold onto the ($wtNode*$) root of the $wt$;
- The leaf nodes doesen't carry child pointers nor $freq*$;
- The leaf nodes should, ideally, hold onto a single char label to be returned on access operations, besides a $wtNode*$ $dad$ pointer.

# Operations

## Access

A interesting way to start the discussion about this operation is comparing it to how it would be if $original$ were to be stored in memory. Accessing a position $i$ in a string is simply getting the char located at that position, if $i$ ∈ [0, $original$.size()], in O(1). Seems really great right? But if we consider the amount of bits stored for this to happen (8*n) such that $n$ = $original.size()$, it can store unecessary amounts of space. Considering the previous example, we would have 88 bits stored just to allow this operation in constant time.

The W.T. implementation solves this by traversing throught the already built $wt$ and acessing the leaf node whose label is the i'th char in $original$ using the $alpha.size()$ as the parameter $b$ and $a = 0$. In this way of accessing, we dont need to alocate any extra space and make the traverse in O(log n) time.

Pseudo-code:
    
    while a!=b
        if access(this->freq, i) = 0
            i = rank0(this->freq,i)
            root = root->l
            b = floor((a+b)/2)
        else
            i = rank1(this->freq,i)
            root = root->r
            a = floor((a+b)/2) + 1
    return current->label

![WT-access-Example](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/access-op-wt.png)

## Rank

The rank operation in Wavelet Trees isn't quite the usual rank0 and rak1 operation of counting bits in a bitvector, here it works as the number of appearences of a given char $c$ until the i-1'th position. Its important to previously emphasize this rank operation is exclusive and have undefined behaviour out of the string's index boundaries. To operate rank0 and rank1 we can use the Jacobson's implementation or simply calculate the naive_rank0 and naive_rank1.

Pseudo-code:

    while a!=b
        if c <= alpha[floor((a+b)/2)]
            i = rank0(this->freq,i)
            root = root->left
            b = floor((a+b)/2)
        else
            i = rank1(this->freq,i)
            root = root->right
            a = floor((a+b)/2) + 1
    return i

![WT-rank-Example](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/rank-op-wt.png)

## Select

The $wt's$ select operator works with a similiar logic as the rank operation, being exclusive as well. It returns the index $j$ of the j'th appearence of the given char $c$, if the char is not present on $original$ or its j exceeds the frequency existent, returns -1, its a recursive function that, in the book's reference function, needs the initial $a$ and $b$ to be passed on by reference. To calculate the simple select0 and select1 operations, we can use the already mentioned and studied jacobson's structure or simply make use the naive_select0 and naive_select1.

Pseudo-code:

    select(root,a,b,c,j)
        if a==b return j
        if c <= alpha[floor((a+b)/2)]
            j = select(root->l,a,floor((a+b)/2),c,j)
            return select0(root->freq,j)
        else 
            j = select(root->r,floor((a+b)/2) + 1,b,c,j)
            return select1(root->freq,j)

![WT-select-Example](https://raw.githubusercontent.com/wiki/Yanneti2/Estruturas-de-dados-Compactas/images/select-op-wt.png)

Useful Media:
* [WT-operations-build-visual](https://youtu.be/JszVzStky1E)
