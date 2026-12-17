
# Python Programming Lab

---

## 1a) Basic Arithmetic Operations

Develop a Python program to read 2 numbers from the keyboard and perform the basic arithmetic operations based on the choice. (1-Add, 2-Subtract, 3-Multiply, 4-Divide).

```python
# Read two numbers from the user
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Display menu
print("Choose operation:")
print("1 - Add")
print("2 - Subtract")
print("3 - Multiply")
print("4 - Divide")

# Read choice
choice = int(input("Enter your choice (1/2/3/4): "))

# Perform operation
if choice == 1:
    print("Result:", num1 + num2)

elif choice == 2:
    print("Result:", num1 - num2)

elif choice == 3:
    print("Result:", num1 * num2)

elif choice == 4:
    if num2 != 0:
        print("Result:", num1 / num2)
    else:
        print("Division by zero is not allowed")

else:
    print("Invalid choice")
```

---

## 1b) Senior Citizen Checker

Develop a program to read the name and year of birth of a person. Display whether the person is a senior citizen or not.

```python
# Read name and year of birth
name = input("Enter your name: ")
year = int(input("Enter your year of birth: "))

# Calculate age
current_year = 2026
age = current_year - year

# Check senior citizen
if age >= 60:
    print(name, "is a Senior Citizen.")
else:
    print(name, "is not a Senior Citizen.")
```

---

## 2a) Fibonacci Sequence

Develop a program to generate Fibonacci sequence of length (N). Read N from the console.

```python
# Read N from the user
n = int(input("Enter the length of Fibonacci sequence: "))

# First two numbers
a = 0
b = 1

print("Fibonacci Sequence:")

for i in range(n):
    print(a, end=" ")
    c = a + b
    a = b
    b = c
```

---

## 2b) List Operations

Write a Python program to create a list and perform the following operations:

- Inserting an element
- Removing an element
- Appending an element
- Displaying the length of the list
- Popping an element
- Clearing the list

```python
# Create a list
my_list = [10, 20, 30, 40]
print("Initial List:", my_list)

# Inserting an element
my_list.insert(2, 25)
print("After inserting 25:", my_list)

# Removing an element
my_list.remove(20)
print("After removing 20:", my_list)

# Appending an element
my_list.append(50)
print("After appending 50:", my_list)

# Displaying length of list
print("Length of the list:", len(my_list))

# Popping an element
popped_element = my_list.pop()
print("Popped element:", popped_element)
print("List after pop:", my_list)

# Clearing the list
my_list.clear()
print("List after clearing:", my_list)
```

---

## 3a) Mean, Variance and Standard Deviation

Read N numbers from the console and create a list. Develop a program to print mean, variance and standard deviation with suitable messages.

```python
import math

# Read number of elements
n = int(input("Enter number of elements: "))
numbers = []

# Read numbers from console
for i in range(n):
    num = float(input("Enter number: "))
    numbers.append(num)

# Calculate Mean
mean = sum(numbers) / n

# Calculate Variance
variance = sum((x - mean) ** 2 for x in numbers) / n

# Calculate Standard Deviation
std_dev = math.sqrt(variance)

# Display results
print("Numbers:", numbers)
print("Mean =", mean)
print("Variance =", variance)
print("Standard Deviation =", std_dev)
```

---

## 3b) Frequency of Each Digit

Read a multi-digit number (as chars) from the console. Develop a program to print the frequency of each digit with a suitable message.

```python
# Read number as characters
num = input("Enter a multi-digit number: ")

# Dictionary to store frequency
freq = {}

# Count frequency of each digit
for digit in num:
    if digit in freq:
        freq[digit] += 1
    else:
        freq[digit] = 1

# Display frequency
print("Digit Frequencies:")

for digit in freq:
    print("Digit", digit, "appears", freq[digit], "times")
```

---

## 4) Ten Most Frequently Appearing Words

Develop a program to print 10 most frequently appearing words in a text file.

**Hint:** Use a dictionary with distinct words and their frequency of occurrences. Sort the dictionary in the reverse order of frequency and display the dictionary slice of the first 10 items.

**Create sample.txt**

```text
python is easy python is powerful python is popular
```

**Code:**

```python
# Open the text file
file = open("sample.txt", "r")

# Read file content
text = file.read().lower()

# Split text into words
words = text.split()

# Dictionary to store word frequency
freq = {}

for word in words:
    if word in freq:
        freq[word] += 1
    else:
        freq[word] = 1

# Sort dictionary by frequency in descending order
sorted_words = sorted(freq.items(), key=lambda x: x[1], reverse=True)

# Print top 10 words
print("10 Most Frequently Appearing Words:")

for word, count in sorted_words[:10]:
    print(word, ":", count)

file.close()
```

---

## 5a) Bubble Sort – Marks in Descending Order

Develop a program to read 6 subject marks from the keyboard for a student. Generate a report that displays the marks from the highest to the lowest score attained by the student.

**Hint:** Read the marks into a 1-dimensional array and sort using the Bubble Sort technique.

```python
# Read 6 subject marks
marks = []

for i in range(6):
    m = int(input("Enter mark: "))
    marks.append(m)

# Bubble Sort (Descending Order)
n = len(marks)

for i in range(n):
    for j in range(0, n-i-1):
        if marks[j] < marks[j+1]:
            # Swap for highest to lowest
            temp = marks[j]
            marks[j] = marks[j+1]
            marks[j+1] = temp

# Display sorted marks
print("Marks from Highest to Lowest:")

for m in marks:
    print(m)
```

---

## 5b) Sum of N Natural Numbers Using Recursion

Write a Python program using recursion to calculate the sum of the first N natural numbers.

```python
# Recursive function to find sum of first N natural numbers
def sum_natural(n):
    if n == 1:
        return 1
    else:
        return n + sum_natural(n-1)

# Read value of N
n = int(input("Enter a number: "))

# Call function and display result
result = sum_natural(n)

print("Sum of first", n, "natural numbers is:", result)
```

---

## 6) Sort Contents of a Text File

Develop a program to sort the contents of a text file and write the sorted contents into a separate text file.

**Hint:** Use string methods strip(), len(), list methods sort(), append(), and file methods open(), readlines(), and write().

**Create input.txt**

```text
banana
apple
mango
grapes
orange
```

**Code:**

```python
# Open the input file
file1 = open("input.txt", "r")

# Read all lines from the file
lines = file1.readlines()

# Create an empty list
words = []

# Remove spaces/newlines and store in list
for line in lines:
    words.append(line.strip())

# Sort the list
words.sort()

# Open output file
file2 = open("output.txt", "w")

# Write sorted contents to output file
for word in words:
    file2.write(word + "\n")

# Close files
file1.close()
file2.close()

print("Contents sorted and written to output.txt")
```

---

## 7) Exception Handling Using DivExp

Develop a function named DivExp which takes TWO parameters a, b, and returns a value c (c=a/b). Write a suitable assertion for a>0 in the function DivExp and raise an exception for when b=0.

Develop a suitable program that reads two console values and calls the function DivExp.

```python
# Function definition
def DivExp(a, b):

    # Assertion for a > 0
    assert a > 0, "Value of a must be greater than 0"

    # Exception if b = 0
    if b == 0:
        raise ZeroDivisionError("Division by zero is not allowed")

    c = a / b
    return c

# Read values from console
a = float(input("Enter value for a: "))
b = float(input("Enter value for b: "))

try:
    result = DivExp(a, b)
    print("Result (a/b) =", result)

except AssertionError as e:
    print("Assertion Error:", e)

except ZeroDivisionError as e:
    print("Exception:", e)
```

---

## 8) Addition of Two Complex Numbers Using Class

Define a function that takes TWO objects representing complex numbers and returns a new complex number with the sum of two complex numbers. Define a suitable class 'Complex' to represent the complex number.

```python
# Define class Complex
class Complex:
    def __init__(self, real, imag):
        self.real = real
        self.imag = imag

# Function to add two complex numbers
def add_complex(c1, c2):
    real_part = c1.real + c2.real
    imag_part = c1.imag + c2.imag

    return Complex(real_part, imag_part)

# Read complex numbers from console
r1 = float(input("Enter real part of first complex number: "))
i1 = float(input("Enter imaginary part of first complex number: "))

r2 = float(input("Enter real part of second complex number: "))
i2 = float(input("Enter imaginary part of second complex number: "))

# Create objects
c1 = Complex(r1, i1)
c2 = Complex(r2, i2)

# Add complex numbers
result = add_complex(c1, c2)

# Display result
print("Sum of complex numbers =", result.real, "+", result.imag, "i")
```

---

## 9) Addition of N Complex Numbers

Develop a program to read N (N >= 2) complex numbers and compute the addition of N complex numbers.

**Text Analysis Tool:** Build a tool that analyses a paragraph: frequency of each word, longest word, number of sentences, etc.

```python
# Define Complex class
class Complex:
    def __init__(self, real, imag):
        self.real = real
        self.imag = imag

# Read number of complex numbers
n = int(input("Enter number of complex numbers (>=2): "))

real_sum = 0
imag_sum = 0

# Read complex numbers
for i in range(n):
    print("Complex Number", i+1)

    r = float(input("Enter real part: "))
    im = float(input("Enter imaginary part: "))

    c = Complex(r, im)

    real_sum += c.real
    imag_sum += c.imag

# Display result
print("Sum of", n, "complex numbers =", real_sum, "+", imag_sum, "i")
```

---

## 10) Data Summary Generator

Develop Data Summary Generator: Read a CSV file (like COVID data or weather stats), convert to dictionary form, and allow the user to run summary queries: max, min, average by column.

**Create weather.csv**

```csv
City,Temperature,Rainfall
Bangalore,28,5
Delhi,35,2
Mumbai,30,10
Chennai,32,4
Kolkata,33,6
```

**Code:**

```python
import csv

# Read CSV file and convert to dictionary
data = {}

with open("weather.csv", "r") as file:
    reader = csv.DictReader(file)

    for row in reader:
        for key, value in row.items():
            if key not in data:
                data[key] = []

            data[key].append(value)

# Display available columns
print("Columns in dataset:", list(data.keys()))

# Ask user for column
col = input("Enter column name for summary: ")

# Convert values to float (skip non-numeric values)
values = []

for v in data[col]:
    try:
        values.append(float(v))
    except:
        pass

# Summary calculations
print("Maximum value:", max(values))
print("Minimum value:", min(values))
print("Average value:", sum(values)/len(values))
```

---

## 11) Student Grade Tracker

Develop Student Grade Tracker: Accept multiple students' names and marks. Store them in a list of tuples or dictionaries. Display summary reports (average, topper, etc.).

```python
# Dictionary to store student data
students = {}

# Read number of students
n = int(input("Enter number of students: "))

# Input student details
for i in range(n):
    name = input("Enter student name: ")
    marks = float(input("Enter marks: "))

    students[name] = marks

# Display student data
print("\nStudent Records:")

for name, marks in students.items():
    print(name, ":", marks)

# Calculate average
avg = sum(students.values()) / len(students)

print("\nAverage Marks:", avg)

# Find topper
topper = max(students, key=students.get)

print("Topper:", topper, "with", students[topper], "marks")
```

---

## 12) Display Folder Contents Recursively

Develop a program to display contents of a folder recursively (Directory) having sub-folders and files (name and type).

```python
import os

# Function to display directory contents recursively
def display_folder(path):
    for item in os.listdir(path):
        full_path = os.path.join(path, item)

        if os.path.isdir(full_path):
            print("Folder :", item)
            display_folder(full_path)  # recursive call

        else:
            print("File :", item)

# Read directory path from user
directory = input("Enter folder path: ")

# Call function
display_folder(directory)
```

---

**End of Python Programming Lab**
