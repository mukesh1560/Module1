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
```python
c1 = 2 + 3j
c2 = 4 - 5j
print("c1:", c1)
print("c2:", c2)
print("c1 + c2:", c1 + c2)
print("c1 * c2:", c1 * c2)
```
## Output
c1: (2+3j)
c2: (4-5j)
c1 + c2: (6-2j)
c1 * c2: (23+2j)
## Result
Demonstrates Python's native complex-number arithmetic.
