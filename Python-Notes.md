dictionary value is mutable
```
>>> mp = {3: [5, 4, 3]}
>>> mp[3].sort()
>>> print(mp)
{3: [3, 4, 5]}
```

deque
```
>>> queue = collections.deque()
>>> queue.append(1)
>>> queue.append(2)
>>> queue.appendleft(3)
>>> print(queue)
deque([3, 1, 2])
>>> queue.popleft()
3
>>> queue.pop()
2
>>> 

```