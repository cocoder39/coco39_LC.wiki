[LC 95: Unique Binary Search Tree II](https://leetcode.com/problems/unique-binary-search-trees-ii/)

Main idea is same as [unique bst i](https://github.com/PuChen0211/Leetcode-Note/wiki/LC-96:-Unique-Binary-Search-Tree) , here we divide and conquer by taking advantage of Tree 

````
class Solution {
public:
    vector<TreeNode*> generateTrees(int n) {
        if (n == 0)
            return {};
        vector<TreeNode*> res = helper(1, n);
        return res;
    }
private:
    vector<TreeNode*> helper(int n1, int n2) {
        vector<TreeNode*> nodes;
        if (n1 == n2) {
            TreeNode* node = new TreeNode(n1);
            nodes.push_back(node);
            return nodes;
        }
        if (n1 > n2) {
            nodes.push_back(nullptr);
            return nodes;
        }
        
        for (int i = n1; i <= n2; i++) {
            vector<TreeNode*> lefts = helper(n1, i - 1);
            vector<TreeNode*> rights = helper(i + 1, n2);
            for (auto left : lefts) {
                for (auto right : rights) {
                     TreeNode* node = new TreeNode(i);
                     node->left = left;
                     node->right = right;
                     nodes.push_back(node);
                }
            }
        }
        return nodes;
    }
};
````