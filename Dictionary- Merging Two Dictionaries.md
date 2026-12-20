## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge(dict1, dict2):
    merged = {**dict1, **dict2}
    return merged

dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

result = merge(dict1, dict2)

print("Merged Dictionary:", result)
```
## Output
<img width="492" height="43" alt="image" src="https://github.com/user-attachments/assets/5019fb0e-5131-4e19-a03a-7ce504a6cb0a" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully executed and verified.
