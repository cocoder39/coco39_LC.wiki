[LC 156:  Binary Tree Upside Down](https://leetcode.com/problems/binary-tree-upside-down/)

Method 1: Recursion
````
TreeNode* upsideDownBinaryTree(TreeNode* root) {
        if (! root) //check initial input
            return nullptr;
        if (! root->left) //left most node
            return root;
        
        TreeNode* cur = root;
        TreeNode* cur_left = root->left;
        TreeNode* cur_right = root->right;
        TreeNode* top = upsideDownBinaryTree(root->left); //return the root of upsideDownBinaryTree
        
        cur->left = nullptr;
        cur->right = nullptr;
        cur_left->left = cur_right;
        cur_left->right = cur;
        
        return top;
    }
````
 