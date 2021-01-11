dictionary value is mutable
```
>>> mp = {3: [5, 4, 3]}
>>> mp[3].sort()
>>> print(mp)
{3: [3, 4, 5]}
```