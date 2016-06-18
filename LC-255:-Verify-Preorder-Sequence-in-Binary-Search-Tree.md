[LC 255: Verify Preorder Sequence in Binary Search Tree](https://leetcode.com/problems/verify-preorder-sequence-in-binary-search-tree/)

[a good reference with follow up](https://segmentfault.com/a/1190000003874375)

Method 1: using stack, T = O(N), S = O(N) where N is the size of input vector.
```
bool verifyPreorder(vector<int>& preorder) {
        stack<int> s;
        int min = INT_MIN;
        
        for (auto num : preorder) {
            if (num < min)
                return false;
            while (! s.empty() && num > s.top()) {
                min = s.top();
                s.pop();
            }
            s.push(num);
        }
        return true;
}
```

* Traversal the vector and maintain a descending order stack. Such a stack can be viewed as pushing left most child of each level into stack. [link to preorder traversal bst]
* Once current element is greater than the top element of stack, current element (RIGHT) is guaranteed to be the root of the right sub tree of a previous element (PARENT). 
* Pop PARENT and elements in its left sub tree out from stack. Update min bound with PARENT.  
* Discarding PARENT and its left sub tree can be viewed as replacing PARENT and its left sub tree with its right sub tree

Method 2: use input vector to mimic stack, T = O(N) and S = O(1)
```
bool verifyPreorder(vector<int>& preorder) {
        int min = INT_MIN;
        int i = -1;
        for (auto num : preorder) {
            if (num < min)
                return false;
            while (i >= 0 && num > preorder[i]) {
                min = preorder[i--];
            }
            preorder[++i] = num;
        }
        return true;
}
```