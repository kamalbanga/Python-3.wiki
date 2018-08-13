### List Copy Reference
```python
a = b = [1,2]
a.append(3)
```
What is `b`? It's `[1,2,3]`.
```python
a = [1,2]
b = a.copy() # deep copy
a.append(3)
```
Now, `b` is still `[1,2]`.