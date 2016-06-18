[LC 298: Binary Tree Longest Consecutive Sequence](https://leetcode.com/problems/binary-tree-longest-consecutive-sequence/)

Main idea is simple, be careful that the base case is 1 consecutive number instead of 0
````
class Solution {
public:
    int longestConsecutive(TreeNode* root) {
        if (! root)
            return 0;
        int cur = 1;
        int res = 1; //ATTENTATION: baseline is 1 instead of 0
        helper(root, cur, res);
        return res;
    }
private:
    void helper(TreeNode* root, int cur, int& res) {
        if (root->left) {
            if (root->left->val == root->val + 1) {
                res = max(res, cur + 1);
                helper(root->left, cur + 1, res);
            }
            else {
                res = max(res, cur);
                helper(root->left, 1, res);
            }
        }
        
        if (root->right) {
            if (root->right->val == root->val + 1) {
                res = max(res, cur + 1);
                helper(root->right, cur + 1, res);
            }
            else {
                res = max(res, cur);
                helper(root->right, 1, res);
            }
        }
    }
};
````