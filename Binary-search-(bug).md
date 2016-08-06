there are several places we need pay attention when coding binary search. 

* one is using `int mid = start + (end - start) / 2` in case of overflow caused by `int mid = (start + end) / 2`
* sometimes we use `while (start < end)`, sometimes use `while (start + 1 < end)`. Pay attention to the difference. In the first case, `end - start >= 1` inside loop, while `end - start >= 2` in second case. The difference really matters. 

> case 1: `mid = start + (end - start) / 2 >= start + 1 / 2 = start`, thus it can happen that `mid == start`. Hence inside the binary search, update start with `start = mid` may cause run time error because searching space is not reduced. 

> case 2: 'mid = start + (end - start) / 2 >= start + 2 /2 > start', getting rid or above problem.
 
> Since `start + (end - start) > start + (end - start) / 2`, `end > mid` in both cases

template 1 
```
int start = 0, end = n - 1; //[start, end]
while (start + 1 < end) //start + 1 == end when breaking 
int mid = start + (end - start) / 2;
```
both `start = mid` and `end = mid` are bug-free updating. 
check both `start` and `end` at the end

template 2
```
start = 0, end = n; //[start, end)
while (start < end) //start == end when breaking
```
maintain the open/close of searching range when updating `start` and `end`. `start = mid + 1`, `end = mid`, `end = mid + 1` are fine, but be careful about `start = mid`, where `mid` should come from `mid = start + (end - start + 1) / 2` rather than `mid = start + (end - start) / 2`. return `start` at the end.

