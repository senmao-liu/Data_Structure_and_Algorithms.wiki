## Ring detection for undirected graph
1. 深度优先或者广度优先都是说如果找到了一条到达某个vertex的路，就立即把这个vertex标记为marked。因为我们只是要遍历，不考虑有多少种路可以到达。
1. 对undirected graph来说，如果到达一个点有两条路，那么就一定有环。但是如果之前是通过vertex1把vertex2放进了queue里面，vertex2计算adjacency的时候就不能再计算vertex1，因为这两个点不构成环。所以，最后实现的方式是：一个vertex只有在被pop出来的时候才被标记为marked，同时counter++。如果有vertex的counter等于2，则立即返回，同时记住这次counter++对应的predecessor（这个predecessor意味着到达这个vertex的第二条path，跟之前的path合力就能recover出来一个完整的环）。
1. 所以在recover环的时候，两条路同时走，append path1, appendleft path2，然后两个path继续往上游找（通过记录的predecessor），直到出现共同的vertex，环就完成了。
1. The other idea which is used in Kraskal's algorithm for minimum spanning tree is that, we use dynamic connection in the same time, when two vertices from a new edge are already connected, we know adding this edge must create a cycle, with these two vertices involved -- we wont be able to find the whole cyclic path.

## Ring detection for directed graph
1. 对directed graph来说，环意味着一个vertex可以走回到自己，所以可以存在由两个甚至单个vertex组成的环。一个无环的有向图，不管是深度优先还是广度优先，都会在有限步以内走到尽头。所以，这里我们不设置marked这个变量。
1. 每当一个vertex被pop出来，其counter就会加一，如果其counter超过了其indegree，那么就意味着graph有环。但是循着此时的predecessor却不一定能recover出来一个完整的环，因为这次的counter++有可能是通过正常渠道实现的——环提前把quota用完了，然后环下一次周期还没来，这时候正常渠道来了。
1. 关于从哪个vertex开始search：首先把indegree为0的vertices全部search一遍。中间加上marked（marked不用于search）。如果num_marked < V，则返回有环。当然中间的搜索如果已经显示有环，那么直接返回有环。
1. Java对class definition有cycle detection，但是只是返回哪个vertex参与了cycle，并没有给出cycle path。从这个角度说，我们也只需要给出一个vertex就行了。

## Definition of topology rank for directed no-ring graph
For a directed graph without ring,
1. Define level-0 vertices are vertices that has zero indegree.
1. Define level-n vertices are vertices that depends on level-x vertices, x <= (n-1) and there is at least one level-(n-1) vertices.

## Topological rank construction for directed no-ring graph
1. Given indegree information, we could know all level-0 vertices using a loop.
1. Within each loop, do breadth first search without marking, when a vertex is visited, set its level to be the level of pointing-from vertex plus one. If a vertex is visited twice or more, take the maximum as its level. Finally, take maximum of levels derived using different level-0 vertices.

## General order of a directed graph (acyclic or cyclic)
1. If a vertex has no outdegree or all pointTo vertices have been marked, then it is last level.
1. Given a vertex, do depth first search (using marked system), if a node is the last one, then append it in post order.
1. 这一点上，breadth first的确做不到。
1. 用DFS做sort的缺点是，其实最后的结果不能保证是先level-0，然后level-1，然后...。比如一个3层的full BST，用DFS会先push底层左侧的两个vertex，然后push中层左侧的vertex（因为此时它的adjacency已经全部都被marked），然后才是底层右侧的两个vertex，然后是中层右侧，然后是root。
1. 用DFS的优点是，它可以无视环。如何用DFS遍历（且只遍历）一个connected component？答案是去掉下游，然后从connected component任何一个点出发，调用DFS(with marked)正好遍历整个connected component（这其实是广义的环）。如何去掉上游（在对应的reverse graph那里是下游）？用DFS做sort，即使有环，在环的部分对上下游的判断是错的，但在非环的部分判断是对的，所以上游是正确的上游。这就是KS算法的精髓。