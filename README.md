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
a = int(input("Enter a number: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
## Output

<img width="1292" height="480" alt="Screenshot 2026-12-15 203813" src="https://github.com/user-attachments/assets/1cc19fcf-8ac5-4282-a613-73786db135cb" />

## Result
Thus, the Python program to check whether a given number is even or odd using if...else conditional statements was successfully executed and verified.


# Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
a = (0 == True) b = (False == False) c = True + True d = False + 9

print("a is", a) print("b is", b) print("c:", c) print("d:", d)

## Output
<img width="1286" height="322" alt="image" src="https://github.com/user-attachments/assets/a11b7bc7-b7dd-4911-96bc-4d3fd41e1d1f" />

## Result
Thus, the Python program to evaluate Boolean and arithmetic expressions involving True and False was successfully executed and the results were verified.

# Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## 🧾 Program
print('T') print('a')
## Output
<img width="1351" height="375" alt="image" src="https://github.com/user-attachments/assets/1aaa761f-4ede-45f1-b96b-edc0b25cb845" />

## Result
Thus, the Python program to print the characters 'T' and 'a' using character literals was successfully executed and verified.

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
a = int(input("Enter real part: ")) b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex number:", x) print("Real part:", x.real) print("Imaginary part:", x.imag)

## Output
<img width="1317" height="417" alt="image" src="https://github.com/user-attachments/assets/da08c312-3fd9-454f-8d50-f04b69d27cdc" />

## Result
Thus, the Python program to create a complex number using real and imaginary parts and display its values was successfully executed and verified.

# Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
a = "Hello" b = 'Python'

print(a) print(b) print(a + " " + b)
## Output
<img width="1292" height="337" alt="image" src="https://github.com/user-attachments/assets/a862146e-128e-4a0a-b07a-e594d278e06c" />

## Result
Thus, the Python program to create, print, and concatenate two strings was successfully executed and verified.
