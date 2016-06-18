[270. Closest Binary Search Tree Value](https://leetcode.com/problems/closest-binary-search-tree-value/)

T = O(h) , S = O(1) where h is the height of input bst
```
int closestValue(TreeNode* root, double target) {
        int res = root->val;
        while (root) {
            res = abs(root->val - target) > abs(res - target) ? res : root->val;
            root = root->val > target ? root->left : root->right;
        }
        
        return res;
    }
```