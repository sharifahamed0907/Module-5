# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```
# Define Calculation1 class
class Calculation1:
    def Summation(self, a, b):
        return a + b


# Define Calculation2 class
class Calculation2:
    def Subtraction(self, a, b):
        return a - b


# Define Derived class inheriting from both Calculation1 and Calculation2
class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        if b == 0:
            return "Undefined (division by zero)"
        return a / b


# Prompt the user to enter two numbers
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))

# Create an object of the Derived class
calc = Derived()

# Call Summation, Subtraction, and Division methods and display results
print("Addition:", calc.Summation(num1, num2))
print("Subtraction:", calc.Subtraction(num1, num2))
print("Division:", calc.Division(num1, num2))
```
## Output Example
```
Enter the first number: 20
Enter the second number: 4
Addition: 24.0
Subtraction: 16.0
Division: 5.0
```
## Result
Thus a Python program has been created to calculate **Add, Sub & Division** using **Multiple Inheritance**.

