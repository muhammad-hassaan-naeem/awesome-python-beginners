# 🐍 Awesome Python for Beginners

> A curated, structured guide to learning Python from scratch — with code examples, exercises, and resources.  
> Maintained by **Muhammad Hassaan Naeem** · Lab Engineer @ SCAT · [LinkedIn](https://www.linkedin.com/in/muhammad-hassaan-naeem-b51610354/)

---

## 👋 Who is this for?

This repository is built specifically for **students learning Python for the first time** at Swedish College of Engineering and Technology (SCAT) and anyone else starting their Python journey.

Every section includes:
- ✅ A clear explanation
- ✅ A working code example
- ✅ A practice exercise
- ✅ Common mistakes to avoid

---

## 📚 Table of Contents

1. [Getting Started](#1-getting-started)
2. [Variables & Data Types](#2-variables--data-types)
3. [Operators](#3-operators)
4. [User Input & Output](#4-user-input--output)
5. [Conditional Statements](#5-conditional-statements)
6. [Loops](#6-loops)
7. [Functions](#7-functions)
8. [Lists](#8-lists)
9. [Tuples](#9-tuples)
10. [Dictionaries](#10-dictionaries)
11. [Sets](#11-sets)
12. [Strings](#12-strings)
13. [File Handling](#13-file-handling)
14. [Error Handling](#14-error-handling)
15. [Modules & Libraries](#15-modules--libraries)
16. [Object-Oriented Programming](#16-object-oriented-programming)
17. [Mini Projects](#17-mini-projects)
18. [Practice Exercises](#18-practice-exercises)
19. [Useful Resources](#19-useful-resources)

---

## 1. Getting Started

### Install Python
Download from [python.org](https://www.python.org/downloads/) — always install the latest version.

### Check your installation
```python
# Open terminal and type:
python --version
# Should show: Python 3.x.x
```

### Your first program
```python
print("Hello, World!")
print("Welcome to Python!")
```

### 🎯 Exercise
Write a program that prints your name, your university, and your course.

### ⚠️ Common mistake
```python
# WRONG — Python is case sensitive
Print("Hello")   # ❌ NameError

# CORRECT
print("Hello")   # ✅
```

---

## 2. Variables & Data Types

### What is a variable?
A variable is a container that stores a value.

```python
# String — text
name = "Hassaan"

# Integer — whole number
age = 25

# Float — decimal number
gpa = 3.75

# Boolean — True or False
is_student = True

# Check the type of any variable
print(type(name))      # <class 'str'>
print(type(age))       # <class 'int'>
print(type(gpa))       # <class 'float'>
print(type(is_student))# <class 'bool'>
```

### Type conversion
```python
# Convert string to integer
num_str = "42"
num_int = int(num_str)
print(num_int + 8)     # 50

# Convert integer to string
age = 25
message = "I am " + str(age) + " years old"
print(message)

# Convert string to float
price = float("19.99")
print(price + 0.01)    # 20.0
```

### 🎯 Exercise
Create variables to store: your name, age, GPA, and whether you are a student. Print all of them with their types.

### ⚠️ Common mistakes
```python
# WRONG — cannot add string and integer directly
age = 25
print("I am " + age + " years old")   # ❌ TypeError

# CORRECT
print("I am " + str(age) + " years old")  # ✅
print(f"I am {age} years old")            # ✅ f-string (recommended)
```

---

## 3. Operators

```python
# Arithmetic operators
print(10 + 3)   # 13  — Addition
print(10 - 3)   # 7   — Subtraction
print(10 * 3)   # 30  — Multiplication
print(10 / 3)   # 3.33 — Division (always float)
print(10 // 3)  # 3   — Floor division (integer result)
print(10 % 3)   # 1   — Modulus (remainder)
print(10 ** 3)  # 1000 — Power / Exponent

# Comparison operators (return True or False)
print(10 > 3)   # True
print(10 < 3)   # False
print(10 == 10) # True
print(10 != 3)  # True
print(10 >= 10) # True

# Logical operators
print(True and False)  # False — both must be True
print(True or False)   # True  — at least one must be True
print(not True)        # False — reverses the result
```

### 🎯 Exercise
Calculate the area and perimeter of a rectangle with width=8 and height=5.

---

## 4. User Input & Output

```python
# Basic input — always returns a string
name = input("Enter your name: ")
print("Hello,", name)

# Input with type conversion
age = int(input("Enter your age: "))
print(f"Next year you will be {age + 1} years old")

# f-strings (the best way to format output)
name = "Hassaan"
age = 25
gpa = 3.75
print(f"Name: {name}, Age: {age}, GPA: {gpa:.2f}")
# Output: Name: Hassaan, Age: 25, GPA: 3.75

# Multiple values in one print
print("Name:", name, "| Age:", age)

# Print with separator and end
print("A", "B", "C", sep="-")      # A-B-C
print("Hello", end=" ")
print("World")                      # Hello World (same line)
```

### 🎯 Exercise
Ask the user for their name and birth year, then calculate and print their age with a friendly message.

### ⚠️ Common mistake
```python
# WRONG — input always returns string
age = input("Enter age: ")
print(age + 5)   # ❌ TypeError: can only concatenate str

# CORRECT
age = int(input("Enter age: "))
print(age + 5)   # ✅
```

---

## 5. Conditional Statements

```python
# Basic if-else
age = int(input("Enter your age: "))

if age >= 18:
    print("You are an adult.")
else:
    print("You are a minor.")

# if-elif-else
score = int(input("Enter your score: "))

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"Your grade is: {grade}")

# Nested if
is_registered = True
has_paid = True

if is_registered:
    if has_paid:
        print("Access granted.")
    else:
        print("Please complete payment.")
else:
    print("Please register first.")
```

### 🎯 Exercise
Write a program that asks for a number and tells the user if it is positive, negative, or zero. Also print if it is even or odd.

### ⚠️ Common mistake
```python
# WRONG — using = instead of == for comparison
if age = 18:   # ❌ SyntaxError

# CORRECT
if age == 18:  # ✅
```

---

## 6. Loops

### for loop
```python
# Loop through a range
for i in range(5):
    print(i)          # 0, 1, 2, 3, 4

for i in range(1, 6):
    print(i)          # 1, 2, 3, 4, 5

for i in range(0, 10, 2):
    print(i)          # 0, 2, 4, 6, 8

# Loop through a list
fruits = ["apple", "banana", "mango"]
for fruit in fruits:
    print(fruit)

# Loop with index using enumerate
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")
```

### while loop
```python
# Count up
count = 1
while count <= 5:
    print(count)
    count += 1

# Password checker
password = ""
while password != "python123":
    password = input("Enter password: ")
print("Access granted!")
```

### break and continue
```python
# break — exits the loop
for i in range(10):
    if i == 5:
        break
    print(i)          # 0, 1, 2, 3, 4

# continue — skips current iteration
for i in range(10):
    if i % 2 == 0:
        continue
    print(i)          # 1, 3, 5, 7, 9
```

### 🎯 Exercise
Write a program that prints the multiplication table (1–10) for any number entered by the user.

### ⚠️ Common mistake
```python
# WRONG — infinite loop (forgetting to update the counter)
count = 1
while count <= 5:
    print(count)      # ❌ Never stops!
    # forgot: count += 1

# CORRECT
count = 1
while count <= 5:
    print(count)
    count += 1        # ✅
```

---

## 7. Functions

```python
# Basic function
def greet():
    print("Hello! Welcome to Python.")

greet()  # Call the function

# Function with parameters
def greet_user(name):
    print(f"Hello, {name}!")

greet_user("Hassaan")

# Function with return value
def add(a, b):
    return a + b

result = add(5, 3)
print(result)          # 8

# Function with default parameter
def greet(name, message="Good morning"):
    print(f"{message}, {name}!")

greet("Ali")                        # Good morning, Ali!
greet("Sara", "Good evening")       # Good evening, Sara!

# Function with multiple return values
def calculate(a, b):
    total = a + b
    difference = a - b
    product = a * b
    return total, difference, product

t, d, p = calculate(10, 3)
print(f"Sum: {t}, Diff: {d}, Product: {p}")
```

### 🎯 Exercise
Write a function that takes a student's marks in 5 subjects and returns their total, average, and letter grade.

### ⚠️ Common mistake
```python
# WRONG — using variable before function is called
print(result)       # ❌ NameError

def add(a, b):
    result = a + b

# CORRECT — call the function first
def add(a, b):
    return a + b

result = add(3, 5)
print(result)       # ✅
```

---

## 8. Lists

```python
# Create a list
students = ["Ali", "Sara", "Ahmed", "Fatima"]

# Access items (index starts at 0)
print(students[0])     # Ali
print(students[-1])    # Fatima (last item)

# Slicing
print(students[1:3])   # ['Sara', 'Ahmed']

# Common list methods
students.append("Hassan")      # Add to end
students.insert(1, "Zara")    # Insert at position
students.remove("Ali")         # Remove by value
students.pop()                 # Remove last item
students.pop(0)                # Remove by index
students.sort()                # Sort alphabetically
students.reverse()             # Reverse the list
print(len(students))           # Number of items

# Check if item exists
if "Sara" in students:
    print("Sara is in the list")

# List with numbers
scores = [85, 92, 78, 95, 88]
print(max(scores))    # 95
print(min(scores))    # 78
print(sum(scores))    # 438
print(sum(scores) / len(scores))  # Average: 87.6

# List comprehension (advanced but useful)
squares = [x**2 for x in range(1, 6)]
print(squares)        # [1, 4, 9, 16, 25]
```

### 🎯 Exercise
Create a list of 5 student scores. Write code to find: the highest score, lowest score, average, and number of students who passed (score >= 50).

---

## 9. Tuples

```python
# Tuples are like lists but CANNOT be changed
coordinates = (10.5, 20.3)
rgb = (255, 128, 0)
person = ("Hassaan", 25, "SCAT")

# Access items (same as lists)
print(coordinates[0])   # 10.5
print(person[-1])       # SCAT

# Unpack tuple
name, age, college = person
print(name)   # Hassaan
print(age)    # 25

# Tuple with one item (note the comma!)
single = (42,)
print(type(single))    # <class 'tuple'>

# Why use tuples?
# Use tuples for data that should NOT change
# e.g. GPS coordinates, RGB colors, database records
```

### ⚠️ Common mistake
```python
# WRONG — trying to modify a tuple
colors = ("red", "green", "blue")
colors[0] = "yellow"   # ❌ TypeError: tuple does not support item assignment

# CORRECT — use a list if you need to modify
colors = ["red", "green", "blue"]
colors[0] = "yellow"   # ✅
```

---

## 10. Dictionaries

```python
# Dictionary — stores key:value pairs
student = {
    "name": "Hassaan",
    "age": 25,
    "gpa": 3.75,
    "is_enrolled": True
}

# Access values
print(student["name"])          # Hassaan
print(student.get("age"))       # 25
print(student.get("phone", "Not found"))  # Not found (safe access)

# Add or update
student["email"] = "hassaan@scat.edu"
student["age"] = 26

# Delete
del student["is_enrolled"]

# Loop through dictionary
for key, value in student.items():
    print(f"{key}: {value}")

# Dictionary methods
print(student.keys())     # All keys
print(student.values())   # All values

# Nested dictionary
classroom = {
    "student1": {"name": "Ali", "score": 85},
    "student2": {"name": "Sara", "score": 92},
}
print(classroom["student1"]["name"])   # Ali
```

### 🎯 Exercise
Create a dictionary for a library book with: title, author, year, available (True/False). Write code to display all details and update the availability.

---

## 11. Sets

```python
# Sets — unordered, no duplicates
fruits = {"apple", "banana", "mango", "apple"}
print(fruits)   # {'apple', 'banana', 'mango'} — duplicate removed

# Add and remove
fruits.add("orange")
fruits.remove("banana")
fruits.discard("grape")  # No error if not found

# Set operations
a = {1, 2, 3, 4, 5}
b = {4, 5, 6, 7, 8}

print(a | b)   # Union: {1,2,3,4,5,6,7,8}
print(a & b)   # Intersection: {4,5}
print(a - b)   # Difference: {1,2,3}

# Remove duplicates from a list using set
scores = [85, 90, 85, 78, 90, 95]
unique_scores = list(set(scores))
print(unique_scores)
```

---

## 12. Strings

```python
text = "Hello, Python World!"

# Basic operations
print(len(text))             # 20
print(text.upper())          # HELLO, PYTHON WORLD!
print(text.lower())          # hello, python world!
print(text.replace("World", "Students"))

# Check contents
print(text.startswith("Hello"))  # True
print(text.endswith("!"))        # True
print("Python" in text)          # True

# Split and join
sentence = "apple,banana,mango"
fruits = sentence.split(",")     # ['apple', 'banana', 'mango']
joined = " - ".join(fruits)      # apple - banana - mango

# Strip whitespace
messy = "   hello   "
print(messy.strip())             # "hello"

# String formatting
name = "Ali"
score = 95.678

# f-string (recommended)
print(f"Student: {name}, Score: {score:.2f}")

# Find and index
print(text.find("Python"))       # 7
print(text.count("l"))           # 3

# Slicing
print(text[0:5])                 # Hello
print(text[-6:])                 # World!
print(text[::-1])                # Reverse the string
```

### 🎯 Exercise
Ask the user to enter a sentence. Count the number of words, vowels, and print it in reverse.

---

## 13. File Handling

```python
# Write to a file
with open("students.txt", "w") as file:
    file.write("Ali\n")
    file.write("Sara\n")
    file.write("Ahmed\n")

# Read entire file
with open("students.txt", "r") as file:
    content = file.read()
    print(content)

# Read line by line
with open("students.txt", "r") as file:
    for line in file:
        print(line.strip())

# Append to file
with open("students.txt", "a") as file:
    file.write("Fatima\n")

# Read all lines into a list
with open("students.txt", "r") as file:
    lines = file.readlines()
    print(lines)   # ['Ali\n', 'Sara\n', ...]

# Working with CSV
import csv

# Write CSV
with open("scores.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["Name", "Score", "Grade"])
    writer.writerow(["Ali", 85, "B"])
    writer.writerow(["Sara", 95, "A"])

# Read CSV
with open("scores.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

### ⚠️ Common mistake
```python
# WRONG — not closing the file
file = open("data.txt", "r")
content = file.read()
# Forgot: file.close() ❌

# CORRECT — use 'with' (auto-closes the file)
with open("data.txt", "r") as file:
    content = file.read()   # ✅ File closes automatically
```

---

## 14. Error Handling

```python
# Basic try-except
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print(f"Result: {result}")
except ValueError:
    print("Error: Please enter a valid number!")
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")
except Exception as e:
    print(f"Unexpected error: {e}")
finally:
    print("This always runs.")

# Raise your own error
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative!")
    if age > 150:
        raise ValueError("Age seems unrealistic!")
    return age

try:
    validate_age(-5)
except ValueError as e:
    print(e)
```

### 🎯 Exercise
Write a calculator program with error handling that catches division by zero and invalid input.

---

## 15. Modules & Libraries

```python
# Built-in modules — no installation needed
import math
print(math.sqrt(16))      # 4.0
print(math.pi)            # 3.14159...
print(math.ceil(4.2))     # 5
print(math.floor(4.9))    # 4

import random
print(random.randint(1, 10))        # Random int 1–10
print(random.choice(["A","B","C"])) # Random choice
random.shuffle([1, 2, 3, 4, 5])    # Shuffle in place

import datetime
today = datetime.date.today()
print(today)                        # 2024-01-15
now = datetime.datetime.now()
print(now.strftime("%d/%m/%Y %H:%M"))

import os
print(os.getcwd())                  # Current directory
print(os.listdir("."))              # List files

import time
time.sleep(2)                       # Pause for 2 seconds

# Install external libraries with pip:
# pip install numpy pandas matplotlib

# numpy — numbers and arrays
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
print(arr.mean())   # 3.0
print(arr.sum())    # 15

# Create your own module
# Save as mymodule.py:
# def greet(name):
#     return f"Hello, {name}!"
#
# Import it:
# import mymodule
# print(mymodule.greet("Ali"))
```

---

## 16. Object-Oriented Programming

```python
# Class — a blueprint
class Student:

    # Constructor — runs when object is created
    def __init__(self, name, age, gpa):
        self.name = name    # Instance attribute
        self.age  = age
        self.gpa  = gpa

    # Method
    def introduce(self):
        print(f"Hi, I am {self.name}, aged {self.age}.")

    def get_grade(self):
        if self.gpa >= 3.5:
            return "Distinction"
        elif self.gpa >= 3.0:
            return "Merit"
        else:
            return "Pass"

    def __str__(self):
        return f"Student({self.name}, GPA: {self.gpa})"


# Create objects (instances)
student1 = Student("Ali", 20, 3.8)
student2 = Student("Sara", 22, 3.2)

student1.introduce()
print(student1.get_grade())   # Distinction
print(student2)               # Student(Sara, GPA: 3.2)

# Inheritance — child class inherits from parent
class GraduateStudent(Student):

    def __init__(self, name, age, gpa, thesis):
        super().__init__(name, age, gpa)  # Call parent constructor
        self.thesis = thesis

    def introduce(self):
        super().introduce()
        print(f"My thesis is: {self.thesis}")


grad = GraduateStudent("Hassaan", 25, 3.9, "ML in Construction")
grad.introduce()
```

### 🎯 Exercise
Create a `BankAccount` class with: balance attribute, deposit(), withdraw(), and get_balance() methods. Add error handling for negative amounts and overdraft.

---

## 17. Mini Projects

Each project below has a starter structure to help you begin.

### Project 1 — Number Guessing Game
```python
import random

def number_guessing_game():
    secret = random.randint(1, 100)
    attempts = 0
    print("Guess the number between 1 and 100!")

    while True:
        guess = int(input("Your guess: "))
        attempts += 1

        if guess < secret:
            print("Too low!")
        elif guess > secret:
            print("Too high!")
        else:
            print(f"Correct! You got it in {attempts} attempts.")
            break

number_guessing_game()
```

### Project 2 — Student Grade Calculator
```python
def calculate_grade(marks):
    average = sum(marks) / len(marks)
    if average >= 90: grade = "A"
    elif average >= 80: grade = "B"
    elif average >= 70: grade = "C"
    elif average >= 60: grade = "D"
    else: grade = "F"
    return average, grade

subjects = ["Maths", "Physics", "CS", "English", "Urdu"]
marks = []

for subject in subjects:
    mark = int(input(f"Enter marks for {subject}: "))
    marks.append(mark)

avg, grade = calculate_grade(marks)
print(f"\nAverage: {avg:.2f}")
print(f"Grade: {grade}")
```

### Project 3 — Simple Quiz App
```python
import random

questions = [
    {"question": "What is 2 ** 10?",
     "options": ["A. 512", "B. 1024", "C. 256", "D. 2048"],
     "answer": "B"},
    {"question": "Which symbol is used for comments in Python?",
     "options": ["A. //", "B. /*", "C. #", "D. --"],
     "answer": "C"},
]

random.shuffle(questions)
score = 0

for q in questions:
    print(q["question"])
    for opt in q["options"]:
        print(opt)
    answer = input("Your answer (A/B/C/D): ").upper()
    if answer == q["answer"]:
        print("✅ Correct!")
        score += 1
    else:
        print(f"❌ Wrong! Answer: {q['answer']}")

print(f"\nScore: {score}/{len(questions)}")
```

### Project 4 — To-Do List App
```python
tasks = []

def show_tasks():
    if not tasks:
        print("No tasks yet.")
    for i, task in enumerate(tasks, 1):
        status = "✅" if task["done"] else "⬜"
        print(f"{i}. {status} {task['name']}")

while True:
    print("\n1. Add task  2. Complete task  3. Show tasks  4. Quit")
    choice = input("Choice: ")

    if choice == "1":
        name = input("Task name: ")
        tasks.append({"name": name, "done": False})
    elif choice == "2":
        show_tasks()
        idx = int(input("Task number to complete: ")) - 1
        tasks[idx]["done"] = True
    elif choice == "3":
        show_tasks()
    elif choice == "4":
        break
```

---

## 18. Practice Exercises

### Beginner Level
1. Print numbers 1–100, but print "Fizz" for multiples of 3, "Buzz" for multiples of 5, and "FizzBuzz" for both
2. Write a program to check if a word is a palindrome (reads same forwards and backwards)
3. Count how many vowels are in a sentence entered by the user
4. Write a simple calculator that keeps running until the user types "quit"
5. Generate a random password of length 8 using letters and numbers

### Intermediate Level
6. Create a function that takes a list of numbers and returns only the even numbers
7. Write a program to find all prime numbers up to 100
8. Create a student marks management system using a dictionary
9. Read a text file and count the frequency of each word
10. Write a program that simulates a simple ATM machine

### Advanced Level
11. Create a class hierarchy: `Animal → Dog → GuideDog` with appropriate methods
12. Build a quiz app that loads questions from a CSV file
13. Write a program that analyzes a CSV file of student marks and produces a summary report
14. Create a simple address book that saves and loads contacts from a file
15. Build a number statistics calculator: mean, median, mode, standard deviation

---

## 19. Useful Resources

### 📖 Free Learning Websites
| Resource | Best for |
|---|---|
| [python.org/docs](https://docs.python.org/3/) | Official reference |
| [w3schools.com/python](https://www.w3schools.com/python/) | Quick reference & examples |
| [realpython.com](https://realpython.com/) | Tutorials and projects |
| [programiz.com/python](https://www.programiz.com/python-programming) | Beginner friendly |
| [geeksforgeeks.org](https://www.geeksforgeeks.org/python-programming-language/) | Problems and explanations |

### 🎥 Free YouTube Channels
| Channel | Why it's good |
|---|---|
| CS50P (Harvard) | Best structured beginner course |
| Corey Schafer | Clear and detailed explanations |
| Tech With Tim | Projects and beginner content |
| Programming with Mosh | Fast and practical |

### 💻 Practice Platforms
| Platform | Focus |
|---|---|
| [hackerrank.com](https://www.hackerrank.com/domains/python) | Coding challenges |
| [leetcode.com](https://leetcode.com/) | Interview problems |
| [codewars.com](https://www.codewars.com/) | Fun coding challenges |
| [replit.com](https://replit.com/) | Code in the browser (no install needed) |

### 📦 Essential Libraries for Beginners
| Library | Use |
|---|---|
| `numpy` | Numbers and arrays |
| `pandas` | Data analysis |
| `matplotlib` | Charts and graphs |
| `requests` | Download from internet |
| `flask` | Build websites |
| `pygame` | Build games |

---

## 🤝 Contributing

Students are welcome to contribute! You can:
- Add new examples
- Fix mistakes
- Add new exercises
- Translate to Urdu

Open a Pull Request or raise an Issue.

---

## 👨‍🏫 About the Author

**Muhammad Hassaan Naeem**  
ML Researcher | Lab Engineer @ Swedish College of Engineering and Technology  
📧 muhammadhassaannaeem426@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/muhammad-hassaan-naeem-b51610354/)  
💻 [GitHub](https://github.com/muhammad-hassaan-naeem)

Based on real teaching experience at SCAT labs and peer-reviewed research in machine learning:
- [Elsevier ASEJ 2024](https://doi.org/10.1016/j.asej.2024.102794)
- [ASCE Inspire 2023](https://doi.org/10.1061/9780784485163.016)

---

⭐ **If this helped you, please star the repository!**  
📢 **Share with your classmates who are learning Python.**
