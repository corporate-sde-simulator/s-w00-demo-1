# Beginner Explanatory Guide: DEMO-001: Fix the Calculator Utility

> **Task Type**: Service Task  
> **Domain/Focus**: Python Fundamentals

---

## 1. The Goal (In-Depth Beginner Explanation)

### The Core Problem
The task at hand involves fixing two critical bugs in a calculator utility that is part of a larger application. This calculator is designed to perform basic arithmetic operations such as addition, subtraction, multiplication, and division. However, during a recent refactor of the code, two specific methods—`subtract` and `divide`—were broken. The `subtract` method incorrectly subtracts the first argument from the second, leading to erroneous results. For instance, calling `subtract(10, 3)` currently returns `-7` instead of the expected `7`. This is a fundamental error because it violates the basic principle of subtraction where the first number should be reduced by the second.

The `divide` method has a different issue. It does not handle division by zero correctly. In Python, attempting to divide by zero raises a `ZeroDivisionError`, which can crash the application if not handled properly. Instead, the application should raise a more user-friendly `ValueError` to inform the user of the mistake without crashing the entire program. Fixing these bugs is crucial because they directly affect the reliability and usability of the calculator utility, which is likely used by other services within the application. If users cannot trust the calculator to perform basic arithmetic correctly, it undermines the entire system's integrity.

### Jargon Buster (Key Terms Explained)
* **Method**: A method is a function that is associated with an object. In Python, methods are defined within a class and can operate on data contained within that class. For example, in our `Calculator` class, `subtract` and `divide` are methods that perform operations on the numbers passed to them.

* **Exception Handling**: This is a programming construct that allows developers to manage errors gracefully. Instead of crashing the program when an error occurs, exception handling lets you define how to respond to specific errors. For instance, in our `divide` method, we want to catch division by zero and raise a `ValueError` instead of letting the program crash.

* **Return Value**: This is the value that a function or method sends back to the caller after execution. For example, when you call `calc.add(2, 3)`, the return value is `5`, which is the result of adding the two numbers.

* **Unit Test**: A unit test is a piece of code that tests a small part of your application, usually a single function or method, to ensure it behaves as expected. In our case, the tests in `test_calculator.py` check if the methods in the `Calculator` class return the correct results for given inputs.

### Expected Outcome
After implementing the required fixes, the calculator utility should behave as follows:

- **Before Fix**: 
  - Calling `subtract(10, 3)` returns `-7`.
  - Calling `divide(10, 0` raises a `ZeroDivisionError`, crashing the application.

- **After Fix**: 
  - Calling `subtract(10, 3)` correctly returns `7`.
  - Calling `divide(10, 0` raises a `ValueError`, providing a clear message to the user without crashing the application.

---

## 2. Related Coding Concepts & Syntax (50% Theory, 50% Practice)

### Concept 1: Exception Handling
#### 📘 Theoretical Overview (50%)
* **Why it exists**: Exception handling is essential in programming because it allows developers to anticipate and manage errors that may occur during execution. Without it, any error would cause the program to crash, leading to a poor user experience. For example, if a user tries to divide a number by zero, the program should not terminate unexpectedly; instead, it should inform the user of the mistake.

* **Key Mechanisms**: In Python, exception handling is done using `try`, `except`, and `finally` blocks. The `try` block contains code that might raise an exception, while the `except` block defines how to handle that exception. The `finally` block, if used, will execute code regardless of whether an exception occurred or not, which is useful for cleanup actions.

#### 💻 Syntax & Practical Examples (50%)
* **Language Syntax**:
  ```python
  try:
      # Code that may raise an exception
      result = a / b
  except ZeroDivisionError:
      # Code to handle the exception
      raise ValueError("Cannot divide by zero.")
  ```

* **Real-World Application**:
  ```python
  def divide(a: float, b: float) -> float:
      try:
          result = a / b
      except ZeroDivisionError:
          raise ValueError("Cannot divide by zero.")
      return result
  ```

In this example, if `b` is zero, the `ZeroDivisionError` is caught, and a `ValueError` is raised instead, preventing the program from crashing.

---

## 3. Step-by-Step Logic & Walkthrough

1. **Step 1: Locate and Analyze the Target File**
   * Navigate to the `src/` folder and open the `calculator.py` file. This file contains the `Calculator` class where the bugs are located.
   * Focus on the `subtract` and `divide` methods. The lines of code to inspect are:
     - `def subtract(self, a: float, b: float) -> float:`
     - `def divide(self, a: float, b: float) -> float:`

2. **Step 2: Input Verification & Validation**
   * For the `subtract` method, ensure that the parameters `a` and `b` are both numbers (floats or integers).
   * For the `divide` method, check if `b` is zero before performing the division.

3. **Step 3: Core Implementation / Modification**
   * In the `subtract` method, change the line `result = b - a` to `result = a - b` to fix the order of subtraction.
   * In the `divide` method, add a check before the division:
     ```python
     if b == 0:
         raise ValueError("Cannot divide by zero.")
     ```

4. **Step 4: Output Verification & Testing**
   * After making the changes, run the tests to verify that the logic is correct. Use the command:
     ```bash
     python -m pytest tests/ -v
     ```
   * Ensure all existing tests pass and add at least one new test to verify the changes.

---

## 4. Detailed Walkthrough of Test Cases

### Test Case 1: Standard / Success Case
* **Description**: This test checks if the `subtract` method correctly returns the expected result.
* **Inputs**:
  ```json
  {
      "a": 10,
      "b": 3
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `subtract` method is called with inputs `10` and `3`.
  2. The method calculates `10 - 3`, which evaluates to `7`.
  3. The result `7` is returned.
* **Expected Output**: `7`

### Test Case 2: Edge Case / Validation Fail
* **Description**: This test checks if the `divide` method raises a `ValueError` when attempting to divide by zero.
* **Inputs**:
  ```json
  {
      "a": 10,
      "b": 0
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `divide` method is called with inputs `10` and `0`.
  2. The method checks if `b` is zero, which it is.
  3. A `ValueError` is raised with the message "Cannot divide by zero."
* **Expected Output**: A `ValueError` is raised, and the message is "Cannot divide by zero."