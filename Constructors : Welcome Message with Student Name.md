# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
```
# Get user input: Accept the student's name from the user
name = input("Enter the student's name: ")

# Define the class Student with a default (non-parameterized) constructor
class Student:
    def __init__(self):
        # Assign the user input (student name) to instance variable self.a
        self.a = name

    # Define a method show to display the constructor type and welcome message
    def show(self):
        print("This is non-parameterized constructor")
        print(f"Welcome, {self.a}!")

# Instantiate the Student class and call the show method
s = Student()
s.show()
```

## Output
```
Enter the student's name: Aarav
This is non-parameterized constructor
Welcome, Aarav!
```

## Result
Thus a Python program has been created that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.
