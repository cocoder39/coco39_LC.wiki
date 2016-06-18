[270. Closest Binary Search Tree Value](https://leetcode.com/problems/closest-binary-search-tree-value/)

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