# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def calculate_area(self):
        return 10 * 5

class Circle(Shape):
    def calculate_area(self):
        return 3.14 * 5 * 5

r = Rectangle()
c = Circle()

print("Rectangle area:", r.calculate_area())
print("Circle area:", c.calculate_area())
```
## Output

<img width="236" height="72" alt="image" src="https://github.com/user-attachments/assets/e0d71439-4f6c-45ef-a9d0-c6e8a4283b3c" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
