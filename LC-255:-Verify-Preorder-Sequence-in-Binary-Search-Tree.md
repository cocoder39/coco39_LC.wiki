[LC 255: Verify Preorder Sequence in Binary Search Tree](https://leetcode.com/problems/verify-preorder-sequence-in-binary-search-tree/)

[a good reference with follow up](https://segmentfault.com/a/1190000003874375)

Method 1: using stack, T = O(N), S = O(N) where N is the size of input vector
Take a look at preorder bst [link]. 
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

* Traversal the vector and maintain a descending order stack. Such a stack can be viewed as pushing left most child of each level into stack. 
* Once current element is greater than the top element of stack, current element (RIGHT) is guaranteed to be the root of the right sub tree of a previous element (PARENT). 
* Pop PARENT and elements in its left sub tree out from stack. Update min bound with PARENT.  
* Discarding PARENT and its left sub tree can be viewed as replacing PARENT and its left sub tree with its right sub tree
