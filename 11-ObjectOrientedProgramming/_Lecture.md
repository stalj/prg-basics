---
marp: true
theme: default
paginate: true
size: 16:9
---

<!--
_class: lead invert
_paginate: false
-->

# Classes and Objects

**Course:** Fundamentals of Programming

---

# After this block, students should understand

- what **object-oriented programming** is,
- the difference between a **class** and an **object**,
- how attributes describe object state,
- how methods describe object behavior,
- how constructors initialize new objects,
- how objects can cooperate with modules and other objects.

---

# Why Do We Need Classes?

Until now, programs were built mainly from:

- variables,
- functions,
- lists and dictionaries,
- files and control structures.

These tools are enough for many tasks, but larger programs need a better way to organize related data and operations.

> Classes let us keep data and behavior together.

---

# Object-Oriented Programming

Object-oriented programming is a way of designing programs around **objects**.

An object represents something that has:

- **state**: what the object knows,
- **behavior**: what the object can do.

Examples:
- an book
- a car
- a bank account
- a student

---

# Object as a Model of Reality

A program does not contain a real car or a real bank account.

It contains a simplified **model** of it.

```text
Real-world thing -> selected features -> object in a program
```

Example:

```text
Car -> brand, model, year -> accelerate(), display_info()
```

> A useful object includes only the information and actions needed for the task.

---

# Class and Object

A **class** is a pattern or blueprint.

An **object** is a concrete instance created from that class.

```text
Class:  Car
Object: Toyota Corolla 2021
Object: Ford Focus 2018
Object: Fiat 500 2020
```

> One class can be used to create many different objects.

---

# Class Definition

In Python, a class is defined with the `class` keyword.

```python
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year

    def display_info(self):
        print(f"Car: {self.brand} {self.model}, year: {self.year}")
```

> This class describes what every `Car` object should contain and what it can do.

---

# Attributes

Attributes are variables stored inside an object.

They describe the object's state.

```python
self.brand = brand
self.model = model
self.year = year
```

For a car object, attributes may describe:

- brand,
- model,
- production year,
- current speed,

---

# Methods

Methods are functions defined inside a class.

They describe object behavior.

```python
def display_info(self):
    print(f"Car: {self.brand} {self.model}, year: {self.year}")
```

Methods usually:

- read object attributes,
- modify object attributes,
- calculate results based on object data,
- print or return information about the object.

---

# Constructor

The constructor initializes a new object.

In Python, the constructor is the special method `__init__()`.

```python
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year
```

> When a new object is created, Python calls `__init__()` automatically.

---

# The Role of `self`

`self` means: **this particular object**.

```python
self.brand = brand
```

This line means:

> store the value from the parameter `brand` as the `brand` attribute of this object.

Each object has its own values.

```python
car1.brand
car2.brand
```

---

# Creating an Object

An object is created by calling the class name like a function.

```python
my_car = Car("Toyota", "Corolla", 2021)
```

Then we can call its methods.

```python
my_car.display_info()
```

The object name works like a variable that stores a reference to the created object.

---

# Many Objects from One Class

```python
car1 = Car("Toyota", "Corolla", 2021)
car2 = Car("Ford", "Focus", 2018)
car3 = Car("Fiat", "500", 2020)

car1.display_info()
car2.display_info()
car3.display_info()
```

All objects use the same class definition.

Each object stores its own attribute values.

---

# Example: Square Class

A square has one important attribute: side length.

It can calculate its area and perimeter.

```python
class Square:
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side * self.side

    def perimeter(self):
        return 4 * self.side
```

---

# Using the Square Class

```python
square1 = Square(4)
square2 = Square(6)

print("Square with side 4")
print("Area:", square1.area())
print("Perimeter:", square1.perimeter())

print("Square with side 6")
print("Area:", square2.area())
print("Perimeter:", square2.perimeter())
```

> The object knows its own side length, so methods do not need it as an extra argument.

---

# Classes and objects in Python

   <https://youtu.be/f0TrMH9s-VE?feature=shared>


---

# Common Beginner Mistakes

| Mistake | Example | How to think about it? |
|---|---|---|
| Missing `self` | `brand = brand` | object attributes need `self.` |
| Calling method on class | `Car.display_info()` | usually call it on an object |
| Forgetting parentheses | `car.display_info` | method call needs `()` |
| Changing state directly | `tv.channel_no = -5` | use methods with validation |
| Too much in one class | one class does everything | split responsibility |

---

# Procedural vs Object-Oriented Thinking

Procedural style asks:

> What steps should the program execute?

Object-oriented style asks:

> What objects take part in the problem, and what should each object know and do?

Both styles are useful.

Classes are especially helpful when a program manages many related pieces of data and behavior.

---

# Summary

This block introduced object-oriented programming foundations:

- classes as blueprints for objects,
- objects as instances with state and behavior,
- attributes, methods, constructors, and `self`,
- string representation with `__str__()`,
- modules containing class definitions,
- objects that model real-world entities.

> The next step is to practice designing classes from problem descriptions.
