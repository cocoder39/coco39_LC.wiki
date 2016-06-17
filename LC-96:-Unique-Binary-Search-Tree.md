[LC 96: Unique Binary Search Tree](https://leetcode.com/problems/unique-binary-search-trees/)

Consider **DP** when facing a "**how many**" problem. 
Suppose G(n) is the number of unique BST, F(i, n) is the number of unique BST selecting i as the root.
Thus G(n) = F(1, n) + F(2, n) + ... + F(n, n) where G(0) = 0, G(1) = 1.

As F(i, n) = G(i - 1) * G(n - i), 
G(n) = G(0) * G(n - 1) + G(1) * G(n - 2) + ... + G(n - 1) * G(0)  

```
int numTrees(int n) {
        vector<int> nums(n+1, 0);
        nums[0] = 1;
        nums[1] = 1;
        for(int i = 2; i <= n; i++){
            for(int j = 0; j < i; j++){
                nums[i] += nums[j] * nums[i-j-1];
            }
        }
        return nums[n];
}
```
Same idea is used to solve [unique bst ii](https://github.com/PuChen0211/Leetcode-Note/wiki/LC-95:-Unique-Binary-Search-Tree-II)