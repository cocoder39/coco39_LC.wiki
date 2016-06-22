[LC 95: Unique Binary Search Tree II](https://leetcode.com/problems/unique-binary-search-trees-ii/)

Main idea is same as [unique bst i](https://github.com/PuChen0211/Leetcode-Note/wiki/LC-96:-Unique-Binary-Search-Tree) , here we divide and conquer the problem by taking advantage of Tree structure.

Supposing the time complexity of building a bst with n nodes is T(n), then T(n) = sum(T(i)*T(n - 1- i)) where 0 <= i <= n, which is exactly the recursive formula of [catalan number](https://en.wikipedia.org/wiki/Catalan_number). Thus T(n) = O(Catalan(n)). 
````
class Solution {
public:
    vector<TreeNode*> generateTrees(int n) {
        if (n == 0)
            return {};
        return helper(1, n);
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

One point is that the `helper()` function can either return `vector<TreeNode*>` or pass `vector<TreeNode*>` as an argument, returns `TreeNode*` makes it complicated. Given left and right bounds, a bunch of unique BSTs will be generated rather than only one BST 