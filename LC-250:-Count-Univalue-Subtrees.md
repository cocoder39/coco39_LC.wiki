[LC 250: Count Univalue Subtrees](https://leetcode.com/problems/count-univalue-subtrees/)

divide-and-conquer: T = O(N) and S = O(1) where N is the number of nodes in tree 
````
class Solution {
public:
    int countUnivalSubtrees(TreeNode* root) {
        isUnival(root);
        return cnt;
    }
private:
    bool isUnival(TreeNode* root) {
        if (! root)
            return true;
        
        if (! root->left && ! root->right) {
            cnt++;
            return true;
        }
        
        bool left = isUnival(root->left);
        bool right = isUnival(root->right);
        if (left && right) {
            if((! root->left || root->val == root->left->val) && (! root->right || root->val == root->right->val)) {    
                cnt++;
                return true;
            }
        }
        return false;
    }
private:
    int cnt = 0;
};
````

Pay attentation to the difference between 
```
bool left = isUnival(root->left);
bool right = isUnival(root->right);
if (left && right) {
        }
```
and 
```
if (isUnival(root->left) && isUnival(root->right)) {
}
```