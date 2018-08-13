## Files

#### Read a file line-by-line into list
```python
with open(filepath) as handle: 
  mylist = handle.read().splitlines()
```
File mode | Code
--------- | ----
Read (default)      | `r`
Write     | `w`
Append    | `a`


## Sets

#### Set intersection
1. `s = set.intersection(s1, s2, s3)`
2. `s = s1 & s2 & s3`

```python
a = s1 | s2     # Union of s1 and s2 
b = s1 & s2     # Intersection of s1 and s2 
c = s1 – s2     # Set difference (items in s1, but not in s2)
d = s1 ^ s2     # Symmetric difference (items in s1 or s2, but not both)
```

## Dictionaries

#### Dictionary comprehension

`stock_prices = {'ACME': 45.23, 'AAPL': 612.78, 'IBM': 205.55, 'HPQ': 37.20, 'FB': 10.75}`

`highvalue_stock_prices = { key:value for key, value in prices.items() if value > 200 }`

## Collections

#### Named tuples
```python
from collections import namedtuple
Point = namedtuple('Point', 'x y')
pt1 = Point(1.0, 5.0)
pt2 = Point(2.5, 1.5)

line_length_squared = (pt1.x-pt2.x)**2 + (pt1.y-pt2.y)**2
```

## Strings
```python
import string
string.ascii_lowercase # 'abcdefghijklmnopqrstuvwxyz'
string.punctuation # '!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~'
```

## Profiling

```
python -m cProfile -o output.prof myscript.py
snakeviz output.prof
```

## Sampling

```python
import random
random.sample(population, SAMPLE_SIZE)
```
Return a _new_ **SAMPLE_SIZE-length** list of unique elements chosen from the population _sequence or set_. Used for random sampling without replacement.

`random.sample(my_set, 5)` returns list of 5 unique elements random sampled from `my_set`. Useful for introspecting a set.

## Unpacking iterables

```python
record = ('Dave', 'dave@example.com', '773-555-1212', '847-555-1212')
name, email, *phone_numbers = user_record
# name is 'Dave', email is 'dave@example.com', phone_numbers is "['773-555-1212', '847-555-1212']"
```

To ignore last elements

```python
name, email, *_ = user_record
```

## Generators

#### Generator Expressions
```python
nums = [1, 2, 3, 4, 5]
s = sum(x * x for x in nums)
```
No list is created, hence it's great for very large lists