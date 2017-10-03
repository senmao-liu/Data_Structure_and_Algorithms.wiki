## Business Requirement for Priority Queue
Priority queue is a data stream with **random-in** (there comes a new data point in random time with random value) and **max-out** (there comes a data extraction in random time with the largest value extracted each time). We need an algorithm to achieve efficient insertion and efficient extraction.

API:
* `is_empty()`
* `insert(x)`
* `extract_max()`
* `show_max()`
* `length()`

## Implementation of Priority Queue
Binary heap is the most popular way to implement the priority queue, it has `log(N)` time for both insertion and extraction, where `N` is the length of the current data.

## Plan of Implementation
1. An array of data (all random numbers, version 1: no tie, version 2: with tie)
1. An array of events (`1` stands for coming of new data point, `-1` stands for leaving of one point, `0` stands for checking of maximum)

## Use Heap to Sort an Array
1. Execute in-place insertion sequentially
2. Execute extraction without popping sequentially