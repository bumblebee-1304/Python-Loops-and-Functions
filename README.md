# Python-Loops-and-Functions

##  Contents

1. [Number Guessing Game](#1-number-guessing-game)
2. [Multiplication Table Generator](#2-multiplication-table-generator)
3. [BMI Calculator](#3-bmi-calculator)

---

## 1. Number Guessing Game

###  Objective
Implement a console-based game where the user guesses a randomly generated secret number within a specified range, using a `while` loop and Python control statements.

###  Key Concepts & Requirements
* **Module**: `random` (`randint` function)
* **Loop Structure**: `while` loop managing up to a set maximum number of attempts (e.g., 3).
* **Control Statements**:
  * `continue`: Skip remaining code block if the input guess is out of range.
  * `break`: Terminate the loop early upon guessing correctly.
  * `else`: Execute fallback messaging when attempts run out without a correct guess.
* **Feedback Logic**:
  * Out-of-range prompt validation
  * Directional cues ("Too high" / "Too low")
  * Success / Failure notifications

---

## 2. Multiplication Table Generator

###  Objective
Construct a script that generates and displays a standard multiplication table (1 through 10) for any input integer using a `for` loop.

###  Key Concepts & Requirements
* **Loop Structure**: `for` loop combined with `range(1, 11)`.
* **Operations**: Iterative multiplication arithmetic.
* **Output Formatting**: Display structured product lines (e.g., `N x i = result`).

---

## 3. BMI Calculator

###  Objective
Build a modular function to calculate Body Mass Index (BMI) based on user-provided physical metrics.

###  Key Concepts & Requirements
* **Formula**: $\text{BMI} = \frac{\text{weight (kg)}}{\text{height (m)}^2}$
* **Function Structure**: `def calculate_bmi(weight, height)` returning the computed index value.
* **Input/Output**: Interactively prompt user for height and weight inputs, returning a formatted result string.
 
```
