# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
x = int(input("Enter first number: "))
y = int(input("Enter second number: "))

f = lambda a, b: a + b

print(f(x, y))

## Output
Enter first number: 12
Enter second number: 8
20
## Result
The program used a lambda function f to add two numbers entered by the user. A lambda function is a small anonymous function written in a single line using the lambda keyword. For the inputs 12 and 8, the output was 20. Thus, the program was executed successfully and the output was verified.
