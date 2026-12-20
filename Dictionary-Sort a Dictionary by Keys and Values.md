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
dictionary = {'c': 'orange', 'a': 'apple', 'b': 'banana'}

print("Original Dictionary:", dictionary)

sort_keys = dict(sorted(dictionary.items()))
print("Sorted by Keys:", sort_keys)

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_values)
```
## Sample Output
<img width="596" height="95" alt="image" src="https://github.com/user-attachments/assets/e13f12ed-f384-46bc-8936-cf8cf96da7e3" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was successfully executed and verified.
