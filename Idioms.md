### Chained comparison operators
```python
if x <= y and y <= z:
  print ('ok')
```
**Better**
```python
if x <= y <= z:
  # do something
```
___
### Ternary operator
```python
a = True
value = 0
if a:
  value = 1
```
**Better**
```python
a = True
value = 1 if a else 0
```

### _in_ keyword
```python
if city == 'Nairobi' or city == 'Kampala' or city == 'Lagos':
  found = True
```
**Better**
```python
city = 'Nairobi'
found = city in {'Nairobi', 'Kampala', 'Lagos'}
```

### Looping over a collection with indices
```python
for i in range(len(my_list)):
  print(i, my_list[i])
```
**Better**
```python
for idx, element in enumerate(my_list):
  print (idx, element)
```

### Looping backwards
```python
colors = ['red', 'green', 'blue', 'yellow']

for i in range(len(colors)-1, -1, -1):
  print colors[i]
```
**Better**
```python
for color in reversed(colors):
  print color
```

### Looping over two collections
```python
names = ['raymond', 'rachel', 'matthew']
colors = ['red', 'green', 'blue', 'yellow']

n = min(len(names), len(colors))
for i in range(n):
  print names[i], '--->', colors[i]
```
**Better**
```python
for name, color in zip(names, colors):
  print name, '--->', color
```
`zip` creates an iterator, not a list, so it's memory-efficient

### Construct a dictionry from pairs
```python
names = ['raymond', 'rachel', 'matthew']
colors = ['red', 'green', 'blue']

d = dict(zip(names, colors))
# {'matthew': 'blue', 'rachel': 'green', 'raymond': 'red'}
```

### Counting with dictionaries
```python
colors = ['red', 'green', 'red', 'blue', 'green', 'red']

d = {}
for color in colors:
    if color not in d:
        d[color] = 0
    d[color] += 1

# {'blue': 1, 'green': 2, 'red': 3}
```
**Better**
```python
d = {}
for color in colors:
    d[color] = d.get(color, 0) + 1
```
**Use collections**
```python
from collections import Counter

Counter(colors)
```
