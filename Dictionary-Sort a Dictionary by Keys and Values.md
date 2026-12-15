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
```
dictionary = {
    'b': 'banana',
    'a': 'apple',
    'd': 'orange',
    'c': 'grapes'
}

sort_by_keys = dict(sorted(dictionary.items()))
sort_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Original Dictionary:", dictionary)
print("Dictionary sorted by keys:", sort_by_keys)
print("Dictionary sorted by values:", sort_by_values)
````
## Sample Output

<img width="791" height="61" alt="image" src="https://github.com/user-attachments/assets/e6b6251f-80e9-4b23-87ae-6e0797a9f3ba" />


## Result
Thus, the Python program that sorts a dictionary's keys in alphabetical order and values in alphabetical order.
