# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program

*AI-assisted reference solution for learning and practice.*

```python
a = int(input("Enter an integer: "))
if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

## Output

```text
Enter an integer: 18
EVEN
```

Additional test case:

```text
Enter an integer: -5
ODD
```

## Result

The remainder after division by 2 determines whether the integer is even or odd.
