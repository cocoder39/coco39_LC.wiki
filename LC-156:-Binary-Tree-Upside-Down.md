[LC 156:  Binary Tree Upside Down](https://leetcode.com/problems/binary-tree-upside-down/)

Method 1: Recursion
* step 1: get the upsidedown_tree of left sub tree by using recursive function
* step 2: re-chain root and its both children nodes 
````
TreeNode* upsideDownBinaryTree(TreeNode* root) {
        if (! root) //check initial input
            return nullptr;
        if (! root->left) //left most node
            return root;

        TreeNode* top = upsideDownBinaryTree(root->left); //return the root of upsideDownBinaryTree
        
        root->left->left = root->right;
        root->left->right = root;
        root->left = nullptr;
        root->right = nullptr;
        return top;
    }
````
* Recursive function should return the root of the final `upsideDownBinaryTree` instead of the `upsideDownBinaryTree` of current left sub tree. The final root should be the left most leave node. 
* Clean up current `root`'s both children links at the end.