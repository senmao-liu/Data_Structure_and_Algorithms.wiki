## Ring detection for undirected graph
1. 深度优先或者广度优先都是说如果找到了一条到达某个vertex的路，就立即把这个vertex标记为marked。因为我们只是要遍历，不考虑有多少种路可以到达。
1. 在detect环的时候，对undirected graph来说，如果到达一个点有两条路，那么久一定有环。但是如果之前是vertex1把vertex2放进了queue里面，vertex2计算adjacency的时候就不能再计算vertex1，因为这两个点不构成环。所以，最后实现的方式是一个vertex只有在被pop出来的时候才被标记为marked。同时counter++。如果有vertex的counter等于2，则立即返回，同时记住这次counter++的edgeTo（这个edgeTo意味着到达这个vertex的第二条path，跟之前的path合作就能recovery出来一个完整的环）。
1. 所以在recover环的时候，两条路同时走，append path1, appendleft path 2，然后两个path继续往上游找（通过记录的edgeTo），直到出现共同的vertex，环就完成了。

## Ring detection for directed graph

## Definition of topology rank for directed no-ring graph

## Topological rank construction for directed no-ring graph