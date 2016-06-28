Given an array `a[]`. Considering two methods: `add(arr[i], n)` which increases `a[i]` by `n`, and `query(L, R)` which returns the cumulative value of `arr[L] + arr[L + 1] + .. arr[R]`.

Consider following queries:
```
add(arr[5], 7);
query();
add(arr[6], 8);
query();
```
it it easy to implement `add()` with O(1) complexity, but the complexity of `query()` is O(n). Binary Index Tree (BIS) is used for this scenario. 

The main idea is storing the cumulative value range by range instead of one by one. Then update the related range instead of updating all cumulative value. It can optimize the query to O(log n)

![binary index tree](http://img.voidcn.com/vcimg/000/002/385/810_be3_382.jpg)

In bit, C[i]' siblings are C[i+(i&-i)] and C[i-(i&-i)]. Children under C[i] is from C[i+(i&-i)+1] to c[i-1]
`C[i]` is the cumulative value from `A[i - (i&-i) + 1]` to `A[i]`. A[0] is a dummy node, which is used to represent the end of query
Once a value A[i] is changed, update the C[i] from i towards upper right. 
Once query(i), accumulate from C[i] towards lower left. 

(1) lowbit(x) returns the value represented by the right most bit 1 of x. 
when x = 5 = 010**1**b, lowbit(5) = 000**1**b = 1;
when x = 12 = 1**1**00b, lowbit(12) = 0**1**00 = 8;

It is achieved by following code. Since `-x = (binary complement of x) + 1`. The first bit 0 in `(binary complement of x)` (or say first 1 in x) would become 1 after execute `(binary complement of x) + 1`. Thus x & -x can detect the first bit 1 in x  
```
int lowbit(int x) {
    return x & -x;
}
```

(2) query() returns the cumulative value. eg. query[13] = query[1101b] = tree[1101b] + tree[1100b] + tree[1000b]  
```
int query(int idx){
    int sum = 0;
    while (idx > 0){
        sum += tree[idx];
        idx -= (idx & -idx);
    }
    return sum;
}
```

(3) tree[0001b] += val, tree[0010b] += val, tree[0100b] += val, tree[1000b] += val
```
void add(int idx ,int val){
    while (idx <= maxIdx){
        tree[idx] += val;
        idx += (idx & -idx);
    }
}
```