1. {Key, Value} pair
1. Key之间是否需要比较大小，如果不能，那么久只能建立un-ordered linked list/array，然后去遍历search。这里的search不是google search这种，不是find，而是given key, find its value.
1. Key之间如果可以比较大小的话，可以建立一个ordered linked list/array，然后用binary search。
    * 对linked list来说，去哪个位置只能用指针一个一个的去走，所以binary search对linked list是不适用的。
    * 对array来说，每次插入一个值，都需要把这个值后面的所有值copy一遍（linked list插入值倒是很方便），所以insert是linear time。
1. 所以说，symbol table的use-case还是针对一个data stream（CS的绝大多数应用都是针对data stream，非常符合商业的应用）——不停的有新data point来（也有可能不停的有data point走）。
1. API:
    * put(key, value)
    * get(key)
    * delete(key)
    * if_contain(key)
1. 最优解：binary search tree.

## 
1. 都是先从API和usecase入手，然后去构建合适的数据结构和算法。
1. 好的算法+笨拙但是稳健的代码，远好于不经过深思熟虑的算法+精巧的代码（然而也难懂、难以维护）
1. 算法是public的，人类对算法的理解性远强于对代码的理解性。所以代码要质朴。

##
1. Python的dict是BST还是hash table? The answer is hash table.
1. Hash table与binary search tree的区别是：前者的建立是很复杂的,insert操作也不见得简单，但是search几乎是constant time。后者的search time差不多是log(n).