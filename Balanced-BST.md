## Background
The typical balanced BST is implemented using 2-3 node tree. The idea is awesome but the deletion operation is quite complicated. Here I propose a different idea: when inserting/deleting, we do a balancing check and re-balance if necessary.

## Introduction
1. Depth of a tree: number of layers in a tree, null tree has depth zero.
1. Depth of a node: number of layers between this node and root in a tree, the value starting from 1 and ending to the tree depth.
1. T-depth of a node: the depth of the subtree taking the node as root, "T" stands for "tree".
    * Node depth is counting top-down. Node T-depth is counting bottom-up.
1. Left/right T-depth (left/right depth for short): the depth of the subtree taking node.leftChild/rightChild as root (this subtree could be null, and the left/right T-depth could be zero).
    * T-depth = max(rightDepth, leftDepth) + 1
    * node.leftDepth = T-depth of node.leftChild
    * `node.depth, node.tDepth, node.leftDepth, node.rightDepth`
1. Balanced: if the difference between node.leftDepth and node.rightDepth is within 1, the node is balanced. If all nodes in a tree are balanced, the tree is balanced.
    * A balanced tree is also perfectly balanced (each later has its maximum possible number of nodes except the bottom layer) - if some layer is not saturated, then there exists a node in above layer has left/right depth short by at least 2. (needs proof, but should be correct)
1. Balancing operation: when we inserting a node or delete a node, the balancing will be changed for all ancestors of this added/deleted node. We check from bottom-up and find the first unbalanced ancestor, do the balancing operation, and stop the bottom-up search. Therefore, the balancing operation satisfies two conditions:
    * The depth of the subtree of this found ancestor is reduced by 1 after balancing, therefore all further ancestors are re-balanced automatically.
    * All nodes in the subtree of this found ancestor are balanced after the balancing operation.

## Case Study, insertion - 1 
* We can see that the first unbalanced ancestor must not be the parent - the insertion actually insert a leaf.

Case-1 Before Balancing             |  Case-1 After Balancing
:-------------------------:|:-------------------------:
<img src="https://github.com/senmao-liu/Data_Structure_and_Algorithms/blob/master/case-1_before_balancing.png" alt="Case-1 Before Balancing" width="300" height="250">  |  <img src="https://github.com/senmao-liu/Data_Structure_and_Algorithms/blob/master/case-1_after_balancing.png" alt="Case-1 Before Balancing" width="330" height="250">

1. Suppose that the inserted node is under `N20` (could be either under `N20.leftChild`, `N20.rightChild`, or `N20` itself), and after the insertion, `N10` becomes unbalanced (not `N30`, not `N20`).
1. `N10`, `N30` are node, `N09+`, `N40+`, `N19`, `N21` could be empty, single node, or a subtree. `N20` is a single node after insertion, before insertion it is either a single node or empty.
1. This assumption is general enough, since `N20` could be empty before insertion. And we know that the first unbalanced ancestor must not be the direct parent.

1. Before the insertion, `N20.leftDepth` is equal to `N20.rightDepth`, due to that:
    * `leftDepth > rightDepth+1` or `leftDepth < rightDepth-1`: not true, since it is already unbalanced before insertion.
    * `leftDepth == rightDepth+1` or `leftDepth == rightDepth-1`: not true, since it will be either unbalanced  or tDepth unchanged after insertion. In actual, it is still balanced and its tDepth is increased by 1.
1. Before the insertion, `N30.leftDepth` is equal to `N30.rightDepth`, due to that:
    * `leftDepth > rightDepth+1`: not true, since it is already unbalanced before insertion.
    * `leftDepth == rightDepth+1`: not true, since it will be unbalanced after insertion.
    * `leftDepth == rightDepth`: true
    * `leftDepth == rightDepth-1`: nor true, since its tDepth won't change after insertion, and can not make `N10` unbalanced.
    * `leftDepth < rightDepth-1`: : not true, since it is already unbalanced before insertion.
1. Before the insertion, `N10.leftDepth` is equal to `N10.rightDepth-1`, due to that:
    * `leftDepth > rightDepth+1` or `leftDepth < rightDepth-1`: not true, since it is already unbalanced before insertion.
    * `leftDepth == rightDepth+1` or `leftDepth == rightDepth`: not true, since it is still balanced after rightDepth increased by 1 due to insertion.

* Based on these three conclusions, we can assume that before the insertion (leftDepth, rightDepth, tDepth):
    * `N20: (max(k-1, 0), max(k-1, 0), k)`
    * `N30: (k, k, k+1)`
    * `N10: (k, k+1, k+2)`
    * When `k=0`, the node `N20` does not exist before insertion, its leftDepth/rightDepth is also 0.

1. Rank checking: `N09+ < N10 < N19 < N20 < N21 < N30 < N40+`. After balancing, it is still satisfied.
1. Balanced and tDepth checking:
    * `N09+`, `N19`, `N21`, `N40+`: off-springs unchanged, therefore tDepths unchanged, balancedness unchanged (balanced).
    * `N30`: leftDepth decreased by 1, rightDepth unchanged. Therefore (leftDepth, rightDepth): (k, k) - before insertion, (k+1, k) - after insertion, (k, k) - after balancing. Balanced after balancing.
    * `N10`: rightDepth changed to be max(k-1, 0). LeftDepth unchanged, which is k. Therefore still balanced.
    * `N20`: rightDepth changed to be k+1 (tDepth of `N10`). LeftDepth changed to be k+1 (tDepth of `N30`). Therefore still balanced.
1. Tree depth check: before insertion - k+2, since `N10: (k, k+1, K+2)`, after insertion: k+3, since now `N10: (k, k+2, k+3)`, after balancing: k+2, since `N20: (k+1, k+1, k+2)`. therefore we don't need to go up to any further ancestor.

## Case Study, insertion - 2
* We can see that the first unbalanced ancestor must not be the parent - the insertion actually insert a leaf.

Case-1 Before Balancing             |  Case-1 After Balancing
:-------------------------:|:-------------------------:
<img src="https://github.com/senmao-liu/Data_Structure_and_Algorithms/blob/master/case-2_before_balancing.png" alt="Case-2 Before Balancing" width="300" height="250">  |  <img src="https://github.com/senmao-liu/Data_Structure_and_Algorithms/blob/73e62e64fb34674e25d69705f8be5304fdb47596/case-2_after_balancing.png" alt="Case-2 Before Balancing" width="330" height="250">

1. Suppose that the inserted node is under `N20` (could be either under `N20.leftChild`, `N20.rightChild`, or `N20` itself), and after the insertion, `N10` becomes unbalanced (not `N30`, not `N20`).
1. `N10`, `N30` are node, `N09+`, `N40+`, `N19`, `N21` could be empty, single node, or a subtree. `N20` is a single node after insertion, before insertion it is either a single node or empty.
1. This assumption is general enough, since `N20` could be empty before insertion. And we know that the first unbalanced ancestor must not be the direct parent.

1. Before the insertion, `N20.leftDepth` is equal to `N20.rightDepth`, due to that:
    * `leftDepth > rightDepth+1` or `leftDepth < rightDepth-1`: not true, since it is already unbalanced before insertion.
    * `leftDepth == rightDepth+1` or `leftDepth == rightDepth-1`: not true, since it will be either unbalanced  or tDepth unchanged after insertion. In actual, it is still balanced and its tDepth is increased by 1.
1. Before the insertion, `N30.leftDepth` is equal to `N30.rightDepth`, due to that:
    * `leftDepth > rightDepth+1`: not true, since it is already unbalanced before insertion.
    * `leftDepth == rightDepth+1`: not true, since it will be unbalanced after insertion.
    * `leftDepth == rightDepth`: true
    * `leftDepth == rightDepth-1`: nor true, since its tDepth won't change after insertion, and can not make `N10` unbalanced.
    * `leftDepth < rightDepth-1`: : not true, since it is already unbalanced before insertion.
1. Before the insertion, `N10.leftDepth` is equal to `N10.rightDepth-1`, due to that:
    * `leftDepth > rightDepth+1` or `leftDepth < rightDepth-1`: not true, since it is already unbalanced before insertion.
    * `leftDepth == rightDepth+1` or `leftDepth == rightDepth`: not true, since it is still balanced after rightDepth increased by 1 due to insertion.

* Based on these three conclusions, we can assume that before the insertion (leftDepth, rightDepth, tDepth):
    * `N20: (max(k-1, 0), max(k-1, 0), k)`
    * `N30: (k, k, k+1)`
    * `N10: (k, k+1, k+2)`
    * When `k=0`, the node `N20` does not exist before insertion, its leftDepth/rightDepth is also 0.

1. Rank checking: `N09+ < N10 < N19 < N20 < N21 < N30 < N40+`. After balancing, it is still satisfied.
1. Balanced and tDepth checking:
    * `N09+`, `N19`, `N21`, `N40+`: off-springs unchanged, therefore tDepths unchanged, balancedness unchanged (balanced).
    * `N30`: leftDepth decreased by 1, rightDepth unchanged. Therefore (leftDepth, rightDepth): (k, k) - before insertion, (k+1, k) - after insertion, (k, k) - after balancing. Balanced after balancing.
    * `N10`: rightDepth changed to be max(k-1, 0). LeftDepth unchanged, which is k. Therefore still balanced.
    * `N20`: rightDepth changed to be k+1 (tDepth of `N10`). LeftDepth changed to be k+1 (tDepth of `N30`). Therefore still balanced.
1. Tree depth check: before insertion - k+2, since `N10: (k, k+1, K+2)`, after insertion: k+3, since now `N10: (k, k+2, k+3)`, after balancing: k+2, since `N20: (k+1, k+1, k+2)`. therefore we don't need to go up to any further ancestor.