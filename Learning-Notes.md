Basic structured data types:

|stack   | queue  | iterator  | bag  |
|---|---|---|---|
|create   |create   |create   |create   |
|push   |enqueue   |hasNext()   | add()  |
|pop   |dequeue   |.next()   |size()   |
|isEmpty   |isEmpty   |   |.iterator()   |
|size   |size   |   |   |

## stack
implementation: linked list, resizing arrays

stack applications:
* Parsing in a complier, expression
* Undo in a WordProcessor/TextEditor
* Back button in web-browser/directory-view
* Function call in operating system or in compiler

## Shell-sort
Explanation: for insertion sort, sometimes one element needs to move left for, say 7, steps (each step a length-1 move). Suppose we perform a 5-sort, then 2-sort, and then 1-sort, then probably this element first make a length-5 move, then make 2 length-1 moves, and because the length-5 move is only one moving step, therefore shell-sort is more efficient than insertion sort.

## Knuth Shuffling
In iteration `i`, uniformly pick integer `r` between `0` and `i`, then swap `a[i]` and `a[r]`.

**Proof**
The total possibility is $n!$, while the random state we could generate is also $n!$ - note that each time we have random state $r$ $(r=1, 2, ..., n)$. So the number of random states matches. Secondly, for any given two different sets of random keys $(s_1, s_2, ..., s_n)$ and $(t_1, t_2, ..., t_n)$, suppose $s_j \ne t_j$ is the last different pair, then the $j$-th element would be different, if this cell is swapped to another place (since the rest of keys are the same for the two sets), then that place would be different.

This algorithm is the same as: randomly pick an integer $i$ between $1$ and $n$, then let the first card to be the $i$-th card. Then randomly generate an integer $j$ between $1$ and $n-1$, let the second card to be the $j$-th card from the remaining. Repeat this until all cards have been draw.

## Merge Sort
Recursion vs no recursion

## Quick Sort
Mergesort use case:
* Java sort for objects.
* Perl, C++ stable sort, Python stable sort, Firefox JavaScript, ...

Quicksort use case:
* Java sort for primitive types.
* C qsort, Unix, Visual C++, Python, Matlab, Chrome JavaScript, ...