# Question-1:
# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program
```
numbers = [10, 20, 30, 40, 50]
print("Sum of list items:", sum(numbers))
```

## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 194620" src="https://github.com/user-attachments/assets/e062321c-e084-40e5-8f2d-07959e981893" />

## Result
The program defined a list of five numbers, used `sum()` to add them, and printed the total, 150. The output is expected from hand tracing; run the program to confirm it.

# Question-2:
# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
l1 = []

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(l1)
```
## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 194951" src="https://github.com/user-attachments/assets/f34440a3-9e00-42fb-a6df-83df401e8892" />

## Result
Thus, the code is executed successfully.

# Question-3:
# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a += s[i]
    return a

s = input("Enter a string: ")
print(remove(s))
```

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ea6492a9-c890-4a37-8537-a0418d7b867a" />

## Result
Thus, the is code executed successfully.

# Question-4:
# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
s = "google"
rev = s[::-1]
if s == rev:
    print("The string is a palindrome.")
else:
    print("The string is not a palindrome.")
```

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/171b8836-4836-4aaa-a515-f5373ffd38e2" />

## Result
Thus, the code is executed successfully.

# Question-5:
# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
x = (1, 'a', 'n', 3, 8, 'z')
print('n' in x)
print(8 in x)
```

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4fd1269c-0877-4fc8-8163-e2c1b043ae80" />

## Result
Thus, the code is executed is successfully.
