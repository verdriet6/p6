
# P6
**Date:** 18/12/2026

---

## 2b) List Operations

Write a Python program to create a list and perform the following operations:
1. Inserting an element
2. Removing an element
3. Appending an element
4. Displaying the length of the list
5. Popping an element
6. Clearing the list

```python
a = [10, 20, 30, 40]
print(a)

a.insert(2, 25)
print(a)

a.remove(20)
print(a)

a.append(50)
print(a)

print(len(a))

print(a.pop())
print(a)

a.clear()
print(a)
```

---

## 3a) Mean, Variance and Standard Deviation

Read N numbers from the console and create a list. Develop a program to print mean, variance and standard deviation with suitable messages.

```python
n = int(input("Enter number of elements: "))
a = []

for i in range(n):
    a.append(float(input("Enter number: ")))

mean = sum(a) / n

total = 0
for x in a:
    total = total + (x - mean) ** 2

variance = total / n
sd = variance ** 0.5

print("Mean =", mean)
print("Variance =", variance)
print("Standard Deviation =", sd)
```

---

## 3b) Frequency of Each Digit

Read a multi-digit number (as chars) from the console. Develop a program to print the frequency of each digit with a suitable message.

```python
num = input("Enter a multi-digit number: ")
freq = {}

for d in num:
    freq[d] = freq.get(d, 0) + 1

for d in freq:
    print("Digit", d, "appears", freq[d], "times")
```

---

## 4) Ten Most Frequently Appearing Words

Develop a program to print 10 most frequently appearing words in a text file.

**Hint:** Use a dictionary with distinct words and their frequency of occurrences. Sort the dictionary in reverse order of frequency and display the first 10 items.

```python
words = open("sample.txt").read().lower().split()
freq = {}

for w in words:
    freq[w] = freq.get(w, 0) + 1

top = sorted(freq, key=freq.get, reverse=True)

for w in top[:10]:
    print(w, ":", freq[w])
```

---

## 5a) Bubble Sort – Marks in Descending Order

Develop a program to read 6 subject marks from the keyboard for a student. Generate a report that displays the marks from the highest to the lowest score attained by the student.

**Hint:** Read the marks into a 1-dimensional array and sort using the Bubble Sort technique.

```python
m = []

for i in range(6):
    m.append(int(input("Enter mark: ")))

for i in range(5):
    for j in range(5):
        if m[j] < m[j+1]:
            m[j], m[j+1] = m[j+1], m[j]

print("Highest to lowest:", m)
```

---

## 5b) Sum of N Natural Numbers Using Recursion

Write a Python program using recursion to calculate the sum of the first N natural numbers.

```python
def add(n):
    if n <= 1:
        return n
    return n + add(n - 1)

n = int(input("Enter a number: "))
print("Sum =", add(n))
```

---

## 6) Sort Contents of a Text File

Develop a program to sort the contents of a text file and write the sorted contents into a separate text file.

**Hint:** Use string methods strip(), len(), list methods sort(), append(), and file methods open(), readlines(), and write().

```python
words = []

for line in open("input.txt").readlines():
    line = line.strip()

    if len(line) > 0:
        words.append(line)

words.sort()

with open("output.txt", "w") as f:
    for w in words:
        f.write(w + "\n")

print("Sorted contents written to output.txt")
```

---

## 7) Exception Handling Using DivExp

Develop a function named DivExp which takes TWO parameters a, b, and returns a value c (c = a/b).

Write a suitable assertion for a > 0 in the function DivExp and raise an exception for when b = 0.

Develop a suitable program that reads two console values and calls the function DivExp.

```python
def DivExp(a, b):
    assert a > 0, "a must be greater than 0"

    if b == 0:
        raise ZeroDivisionError("b cannot be 0")

    return a / b

a = float(input("Enter a: "))
b = float(input("Enter b: "))

try:
    print("Result =", DivExp(a, b))

except (AssertionError, ZeroDivisionError) as e:
    print("Error:", e)
```

---

## 8) Addition of Two Complex Numbers Using Class

Define a function that takes TWO objects representing complex numbers and returns a new complex number with the sum of two complex numbers.

Define a suitable class Complex to represent the complex number.

```python
class Complex:
    def __init__(self, real, imag):
        self.real = real
        self.imag = imag

def add(a, b):
    return Complex(a.real + b.real, a.imag + b.imag)

c1 = Complex(float(input("Real 1: ")), float(input("Imaginary 1: ")))

c2 = Complex(float(input("Real 2: ")), float(input("Imaginary 2: ")))

c = add(c1, c2)

print("Sum =", c.real, "+", c.imag, "i")
```

---

## 9) Addition of N Complex Numbers

Develop a program to read N (N >= 2) complex numbers and compute the addition of N complex numbers.

```python
class Complex:
    def __init__(self, real, imag):
        self.real = real
        self.imag = imag

n = int(input("How many numbers (2 or more): "))

total = Complex(0, 0)

for i in range(n):
    total.real += float(input("Real: "))
    total.imag += float(input("Imaginary: "))

print("Sum =", total.real, "+", total.imag, "i")
```

---

## 10) Data Summary Generator

Develop a Data Summary Generator: Read a CSV file (like COVID data or weather stats), convert it to dictionary form, and allow the user to run summary queries such as max, min, and average by column.

```python
import csv

rows = list(csv.DictReader(open("weather.csv")))

col = input("Enter Temperature or Rainfall: ")

if col in ["Temperature", "Rainfall"]:
    values = []

    for row in rows:
        values.append(float(row[col]))

    print("Max =", max(values))
    print("Min =", min(values))
    print("Average =", sum(values) / len(values))

else:
    print("Invalid column")
```

---

## 11) Student Grade Tracker

Develop a Student Grade Tracker: Accept multiple students' names and marks. Store them in a list of tuples or dictionaries. Display summary reports (average, topper, etc.).

```python
s = {}

for i in range(int(input("How many students: "))):
    name = input("Name: ")
    s[name] = float(input("Marks: "))

for name in s:
    print(name, ":", s[name])

top = max(s, key=s.get)

print("Average =", sum(s.values()) / len(s))
print("Topper =", top, s[top])
```

---

## 12) Display Folder Contents Recursively

Develop a program to display contents of a folder recursively (Directory) having sub-folders and files (name and type).

```python
import os

def show(path):
    for name in os.listdir(path):
        full = os.path.join(path, name)

        if os.path.isdir(full):
            print("Folder:", name)
            show(full)

        else:
            print("File:", name)

show(input("Enter folder path: "))
```

---

**End of P6**
