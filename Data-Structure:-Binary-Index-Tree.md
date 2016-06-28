Given an array `a[]`. Considering two methods: `add(arr[i], n)` which increases `a[i]` by `n`, and `query(L, R)` which returns the cumulative value of `arr[L] + arr[L + 1] + .. arr[R]`.

Consider following queries:
```
add(arr[5], 7);
query();
add(arr[6], 8);
query();
```
it it easy to implement `add()` with O(1) complexity, but the complexity of `query()` is O(n). Binary Index Tree (BIS) is used for this scenario. 

The main idea is storing the cumulative value segment by segment instead of one by one. Then update the related segment instead of updating all cumulative value. It can optimize the query to O(log n)

Firstly introduce a method follws:
```
int lowbit(int x) {
    return x & -x;
}
```
