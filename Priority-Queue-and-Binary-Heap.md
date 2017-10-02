## Business Requirement for Priority Queue
For a data stream (there comes new data point randomly) with random data extraction, and for every extraction, we only extract the largest value. We need an algorithm to achieve efficient insertion and efficient extraction.

API:
* `is_empty()`
* `insert(x)`
* `extract_max()`
* `show_max()`
* `length()`

## Implementation of Binary Heap
Binary heap is the most popular way to implement the priority queue, it has `log(N)` time for both insertion and extraction, where `N` is the length of the current data.

## Plan of Implementation
1. An array of data (all random numbers, version 1: no tie, version 2: with tie)
1. An array of events (`1` stands for coming of new data point, `-1` stands for leaving of one point, `0` stands for checking of maximum)

## Use Heap to Sort an Array
1. Execute in-place insertion sequentially
2. Execute extraction without popping sequentially