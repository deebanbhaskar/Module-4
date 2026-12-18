# Student Name: DEEBAN B

**Registration Number:** 212226040095

## 1. Classes and Objects: Calculate the Area of a Circle

### 🎯 Aim
To calculate the area of a circle from its radius using a class named `cse` and method `mech`.

### 🧠 Algorithm
1. Import `math` and define the class `cse`.
2. Define `mech` to calculate the area as `pi * radius ** 2`.
3. Read the radius, create an object, and call the method.
4. Display the area to two decimal places.

### 💻 Program
```python
import math

class cse:
    def mech(self, radius):
        return math.pi * radius ** 2

radius = float(input())
circle = cse()
print(f"Area of circle: {circle.mech(radius):.2f}")
```

### Output
```text
Input: 7
Area of circle: 153.94
```

### Result
The class method calculates and displays the circle's area for the given radius.

## 2. Dictionary Operations: Merging Two Dictionaries

### 🎯 Aim
To merge two dictionaries, with the second dictionary's value taking precedence for duplicate keys.

### 🧠 Algorithm
1. Define two dictionaries with key-value pairs.
2. Define a function that combines them using dictionary unpacking.
3. Print the merged dictionary.

### 💻 Program
```python
def merge(dict1, dict2):
    return {**dict1, **dict2}

first = {'a': 1, 'b': 2}
second = {'b': 3, 'c': 4}
merged = merge(first, second)
print(merged)
```

### Output
```text
{'a': 1, 'b': 3, 'c': 4}
```

### Result
The program combines both dictionaries and uses the second dictionary's value for the repeated key.

## 3. Dictionary: Sort by Keys and Values

### 🎯 Aim
To display a dictionary sorted by its keys and, separately, by its values.

### 🧠 Algorithm
1. Define a dictionary of names and numeric values.
2. Sort its items by key and convert the result to a dictionary.
3. Sort its items by value and convert the result to a dictionary.
4. Print both sorted dictionaries.

### 💻 Program
```python
scores = {'b': 2, 'a': 3, 'c': 1}

sorted_by_keys = dict(sorted(scores.items()))
sorted_by_values = dict(sorted(scores.items(), key=lambda item: item[1]))

print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

### Output
```text
Sorted by keys: {'a': 3, 'b': 2, 'c': 1}
Sorted by values: {'c': 1, 'b': 2, 'a': 3}
```

### Result
The program displays the dictionary in ascending key order and ascending value order.

## 4. Exception Handling: Avoiding Index Errors

### 🎯 Aim
To handle an `IndexError` raised when accessing an element beyond a list's valid indices.

### 🧠 Algorithm
1. Define a list with three integers.
2. Try to access an element at index 5.
3. Catch `IndexError` and display a clear message.

### 💻 Program
```python
list1 = [10, 20, 30]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

### Output
```text
You're out of list range
```

### Result
The program catches the out-of-range access and displays the specified message.

## 5. File Handling: Count Lines Not Starting with 'T'

### 🎯 Aim
To count the lines in `story.txt` that do not start with the uppercase letter `T`.

### 🧠 Algorithm
1. Open `story.txt` in read mode.
2. Initialize a counter to zero.
3. For each line, increment the counter if it does not start with `T`.
4. Print the count after the file is read.

### 💻 Program
```python
count = 0

with open("story.txt", "r", encoding="utf-8") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print(count)
```

### Output
For the sample `story.txt` contents shown below:
```text
The sun rises.
Trees are tall.
A bird sings.
Today is bright.
```
The program prints:
```text
1
```

### Result
The program counts and displays lines in the input file that do not begin with uppercase `T`.