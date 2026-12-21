# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
Add Code here
```
# Define a dictionary with string keys and string values
my_dict = {
    "banana": "yellow",
    "apple": "red",
    "cherry": "crimson",
    "apricot": "orange",
}

# Sort by keys in alphabetical order
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort by values in alphabetical order
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the original and sorted dictionaries
print("Original dictionary:", my_dict)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```
## Sample Output
```
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'crimson', 'apricot': 'orange'}
Sorted by keys: {'apple': 'red', 'apricot': 'orange', 'banana': 'yellow', 'cherry': 'crimson'}
Sorted by values: {'cherry': 'crimson', 'apricot': 'orange', 'apple': 'red', 'banana': 'yellow'}
```
## Result

A Python program using sorted() and dict() successfully sorts a dictionary alphabetically by both its keys and its values while displaying the original and sorted dictionaries.
