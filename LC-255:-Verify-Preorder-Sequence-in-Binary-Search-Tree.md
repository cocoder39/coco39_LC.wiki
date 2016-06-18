[LC 255: Verify Preorder Sequence in Binary Search Tree](https://leetcode.com/problems/verify-preorder-sequence-in-binary-search-tree/)

[a good reference](https://segmentfault.com/a/1190000003874375)

Method 1: 

1. if there exists only one element in sub array, return true.
2. if there exists more than one elements in sub array: 

   > * traversal to the end of sub array or
   > * traversal to the element which is greater than current root val. It is the partition index of left sub tree and right sub tree. if there is element in right sub tree that is less than root, return false;

