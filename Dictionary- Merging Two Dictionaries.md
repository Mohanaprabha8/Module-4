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
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}

def merge():
    return {**dict1, **dict2}

print("Merged dictionary:", merge())
```
## Output
<img width="486" height="150" alt="Screenshot 2026-12-10 201721" src="https://github.com/user-attachments/assets/e6db8bdb-41ea-43e4-9aa3-0be7a0202df6" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was executed successfully and the output was verified.
