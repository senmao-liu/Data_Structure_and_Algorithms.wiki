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
    * A balanced tree is also perfectly balanced (each later has its maximum possible number of nodes except the bottom layer) - if some layer is not saturated, then there exists a node in above layer has left/right depth short by at least 2.