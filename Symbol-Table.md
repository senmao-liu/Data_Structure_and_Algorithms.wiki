{Key, Value} pair

Key之间是否需要比较大小，如果不能，那么久只能建立un-ordered linked list/array，然后去遍历search。
这里的search不是google search这种，不是find，而是given key, find its value.

Key之间如果可以比较大小的话，可以建立一个ordered linked list/array，然后用binary search。
对linked list来说，去哪个位置只能用指针一个一个的去走，所以binary search对linked list是不适用的。
对array来说，每次插入一个值，都需要把这个值后面的所有值copy一遍（linked list插入值倒是很方便），所以insert是linear time。

所以说，use case还是针对一个data stream（CS的绝大多数应用都是针对data stream，非常符合商业的应用）——不停的有新data point来（也有可能不停的有data point走）。

API:
put(key, value)
get(key)
delete(key)
if_contain(key)

最优解：binary search tree.

