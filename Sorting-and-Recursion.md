## Basic structured data types:

|stack   | queue  | iterator  | bag  |
|---|---|---|---|
|create   |create   |create   |create   |
|push   |enqueue   |hasNext()   | add()  |
|pop   |dequeue   |.next()   |size()   |
|isEmpty   |isEmpty   |   |.iterator()   |
|size   |size   |   |   |

## Stack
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
1. The performance of quick-sort relies greatly on the selection of partition keys, therefore the algorithm suggests a shuffling before the sorting. Here we propse a method to improve the selection of partition keys - to make each key closer to the corresponding middle point (median). The method is, instead of randomly picking one value, randomly picking $K$ values ($K$ could be 3, 5, or higher, but according to our investigation, 5 is enough, we won't gain that much by going beyond 5), then find the middle one among these $K$ values (median), then swap this middle one with the first value of the whole subarray, then start the splitting （the splitting in quick-sort is like 对接二分，两个盾构机相向而行，正确的留下， 错误的互换，直到相遇）.

2. Here is the simulation code (to select proper value for $K$):
```python
import numpy as np

N = 10000
M = 10000
upper_bound_K = 20

vec = np.arange(N)
K = np.arange(start=1, stop=upper_bound_K, step=2)
ratio = np.full((len(K),), None, dtype=float)
theoretical_variance = (N*N-1)/12

for i, k in enumerate(K):
    sample = [np.median(np.random.choice(vec, size=k, replace=False))
              for i in np.arange(M)]
    sample = np.array(sample)
    ratio[i] = np.var(sample)/theoretical_variance
    print("k = %2d, mean: %7.2f, var: %10.2f, ratio: %5.2f%%" %
          (k, np.mean(sample), np.var(sample), ratio[i]*100))
```
* Here is the result:
```python
k =  1, mean: 4993.96, var: 8312260.79, ratio: 99.75%
k =  3, mean: 5041.19, var: 4995541.68, ratio: 59.95%
k =  5, mean: 5008.24, var: 3548260.63, ratio: 42.58%
k =  7, mean: 4992.65, var: 2824385.87, ratio: 33.89%
k =  9, mean: 4990.13, var: 2264805.98, ratio: 27.18%
k = 11, mean: 5010.28, var: 1921166.79, ratio: 23.05%
k = 13, mean: 4995.26, var: 1677672.02, ratio: 20.13%
k = 15, mean: 4980.39, var: 1480211.34, ratio: 17.76%
k = 17, mean: 5003.84, var: 1314474.02, ratio: 15.77%
k = 19, mean: 4998.61, var: 1191109.57, ratio: 14.29%
```
* By using $K = 3, 5, ...$, we get similar expection, and the variance decreases to 60.45%, 43.24%, .... We see that the decreasing after $K=5$ is not that significant, therefore we suggest using $K \le 5$.

4. The computational burden for adding this `mimic-distribution-take-median` step is
    1. generating random number 5 times (which is constant time, since we do not need to shuffle the array, just generate 5 random numbers from $[0, 1]$, then multiply by the length of the array and take integer);
    2. finding its median (finding median from 5 numbers, constant time);
    3. making the swap (constant time).

5. How many times we need for this operation? For a length $N$ array ($N = 2^k \times 10$), this operation will be done $k$ layers (this is the ideal case, but since we get better partition key, the actual implementation of sort is even closer to the ideal case then before), each layer ($i$-th layer, $i=1, ...$) we have to make $2^(i-1)$ operations, the total number is $2^k-1$, which is $N/10-1$. Therefore this is affordable, given that for any subarray with length no more than 10, we will use insertion sort.

## Sorting use cases
Mergesort use case:
* Java sort for objects.
* Perl, C++ stable sort, Python stable sort, Firefox JavaScript, ...

Quicksort use case:
* Java sort for primitive types.
* C qsort, Unix, Visual C++, Python, Matlab, Chrome JavaScript, ...

## Merge Sort and Quick Sort - Summary
1. Merge sort is based on a fact that "merge two sorted array is linear time", then we do this merge $log(n)$ layers (not $log(n)$ times), this is why its complexity is $nlog(n)$.
2. Quick sort is based on a fact that "bi-partition an array given a partition value is linear time", then we do this bi-partition $log(n)$ layers (again, not $log(n)$ times), this is why its complexity is also $nlog(n)$.
3. Therefore quick sort should be named "bi-partition sort". On the other hand, merge sort can be called "bi-merge sort".
4. Merge sort merges two arrays by location, therefore we could achieve exactly $nlog(n)$ as complexity. As a comparison, quick sort (bi-partition sort) bi-partitions an array by a specific value, and this value can not be guaranteed to be the median, therefore its complexity is by-expectation $nlog(n)$, and selecting a middle value is extremely import - the original version of the algorithm suggests a shuffling before the sorts, and the improved version of the algorithm suggests a quick-sampling (e.g., middle number of 3 middle numbers) to better approximate the median.
5. Both merge sort (we can call it bi-merge sort) and quick sort (bi-partition sort) can be extend to high-order cases. For merge sort, we can merge $K$ ($K \ge 2$) arrays (we can prove that it is still linear time). For quick sort, we can use a quick sampling to find the $K$-partition values (quantiles), then $K$-partition an array (needs extra storage spaces).
6. In small array size cases (no more than 10 or 16), use insertion sort.

## On recursion and non-recursion
Function call is actually a stack structure, recursion, therefore, is a way of calling functions using stack. Therefore, for any recursion algorithm, we could implement a non-recursion version using stack control.

Take Fibonacci calculation as example, recursion code:
```python
def F_c(n):
    if n >= 2:
        return F_c(n-1) + F_c(n-2)
    else:
        return 1
```
We could see that the actual function call stack would read the number `n`, if it is greater than 2, then insert `n-1` and `n-2` to the stack. The calculation is finished when the stack is empty. Here is the stack version:
```python
F = []
n = 10
F.append(n)

F_c = []
while F:
    a = F.pop()
    print(a)
    print(type(a))
    if a >= 2:
        F.append(a-1)
        F.append(a-2)
    else:
        F_c.append(1)
print(sum(F_c))
```