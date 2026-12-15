# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
try:
    print(lis[5])
except:
    print("You're out of list range")
```

## Output
<img width="712" height="309" alt="528263781-cff74a21-5ff7-4ee7-839b-966e41c96703" src="https://github.com/user-attachments/assets/5e4cf5fa-e561-46d9-a4f2-29644f62ccfb" />

## Result
The program executed successfully.
