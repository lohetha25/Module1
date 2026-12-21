# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program

*AI-assisted reference solution for learning and practice.*

```python
a = int(input("Real part: "))
b = int(input("Imaginary part: "))
x = complex(a, b)
print("Complex number:", x)
print("Real:", x.real)
print("Imaginary:", x.imag)
```

## Output

```text
Real part: 7
Imaginary part: -3
Complex number: (7-3j)
Real: 7.0
Imaginary: -3.0
```

## Result

The complex constructor creates a number, and its real and imaginary attributes retrieve the two components.
