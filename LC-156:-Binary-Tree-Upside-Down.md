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
* Recursive function should return the root of the final `upsideDownBinaryTree` instead of the `upsideDownBinaryTree` of current left sub tree. The final root should be the left most leave node. 
* Back up current `root` (`cur`), `root->left` (`cur_left`) and `root->right` (`cur_right`) since the `cur_left`'s left sub tree and right sub tree would be override by recursion.  
* Clean up `cur`'s both children.