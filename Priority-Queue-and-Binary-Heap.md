## Business Requirement for Priority Queue
Priority queue is a data stream with **random-in** (there comes a new data point in random time with random value) and **max-out** (there comes a data extraction in random time with the largest value extracted each time). We need an algorithm to achieve efficient insertion and efficient extraction.

API:
* `is_empty()`
* `insert(x)`
* `extract_max()`
* `show_max()`
* `length()`

## Implementation of Priority Queue
Binary heap is the most popular way to implement the priority queue, it has `log(N)` time for both insertion and extraction, where `N` is the length of the current queue.

## Explanation of Binary Heap
1. Binary Heap is a binary tree such that the leadership is larger than any of its team-member.
1. This is the requirement and is the only requirement for binary heap.
1. Therefore, the only thing we need to do when new data comes and new extraction occurs, is to restore the heap structure.
11. For insertion, it is equivalent to when a point becomes larger in the heap. Exchange this point with its manager, if it is still greater than its manager (whom used to be its skip-level manager) after promotion, do the exchange agin. We repeat this until it is in correct place - either its manager is larger than it, or it becomes the CEO.
11. For extraction, it is equivalent to when a point becomes smaller in the heap. Then we （择优立储）exchange it with its best team-member. If this point is still lower than one of its team-member after demotion, do that again. We repeat this until it is greater than all its team-members (i.e., becomes a qualifies manager in certain level) or it becomes a basic-level member.
11. We can see that both promotions and demotions require at most `log(N)` operations, since the depth of the heap is `log(N)`.
11. So, this is the power of hierarchy - a team of size `N` could be managed effectively in only `log(N)` levels.

## Plan of Implementation
1. An array of data (all random numbers, potentially with tie)
1. An array of events (`1` stands for coming of new data point, `-1` stands for leaving of one point, `0` stands for checking of maximum)

## Use Heap to Sort an Array
1. Execute in-place insertion sequentially
2. Execute extraction without popping sequentially