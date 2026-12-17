# Python-OOPS-Concepts
Hands-on implementation of Object-Oriented Programming (OOPS) concepts in Python covering Abstraction, Encapsulation, Inheritance, Polymorphism, and Classes/Objects.
# Python OOPS Concepts

This repository contains a Jupyter Notebook demonstrating the core principles of **Object-Oriented Programming (OOPS)** in Python using a practical `Employee`, `Developer`, and `Manager` example.

## Concepts Covered
- **Abstract Class & Abstract Method:** Implemented using Python's `abc` module (`ABC` and `@abstractmethod`) in the base `Employee` class.
- **Encapsulation:** Protects sensitive data (`__salary` private attribute) and provides controlled access via `get_salary()` and `set_salary()` methods with validation.
- **Inheritance:** `Developer` and `Manager` subclasses inherit attributes and methods from the parent `Employee` class using `super()`.
- **Polymorphism:** Overrides the `work()` method in `Developer` and `Manager` to provide role-specific behaviors through a unified interface.
- **Classes & Objects:** Instantiates and interacts with `Developer` and `Manager` objects.

## Files Included
- `OOPS Concepts in Python.ipynb` – Complete Jupyter Notebook with code and outputs.
