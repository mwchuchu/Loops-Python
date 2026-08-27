# Loops in Python

This repository contains a Jupyter Notebook covering **loops and repeated execution in Python**, including `for` loops, `while` loops, the `range()` function, and loop-control statements such as `break` and `continue`.

## 📘 Notebook

**Notebook:** `PY0101EN-3-2-Loops.ipynb`

The notebook is part of the IBM Skills Network Python learning material and provides hands-on examples and exercises for working with loops in Python.

## 🎯 Learning Objectives

After completing this notebook, you will be able to:

- Work with loop statements in Python.
- Use `for` loops to repeat operations over sequences.
- Use `while` loops for condition-based repetition.
- Use the `range()` function to generate sequences of numbers.
- Iterate through lists and access their elements.
- Access both indexes and values while iterating through a list.
- Modify list elements using loops.
- Control loop execution using `break` and `continue`.

## 📚 Topics Covered

### 1. `range()`

The notebook introduces the `range()` object and demonstrates how it can be used to generate an ordered sequence of numbers.

### 2. `for` Loops

The notebook also demonstrates:

- Iterating through a numeric range.
- Directly iterating over list elements.
- Changing list elements inside a loop.
- Using `enumerate()` to access both an index and its corresponding element.

Example:

```python
for i, square in enumerate(squares):
    print(i, square)
```

### 3. `while` Loops

A `while` loop repeatedly executes a block of code while a specified condition remains `True`.

The notebook demonstrates using a `while` loop when the number of required iterations depends on a condition.

### 4. `break`

The `break` statement immediately terminates the loop in which it appears.

### 5. `continue`

The `continue` statement skips the current iteration and moves to the next iteration.

The notebook also demonstrates combining `break` and `continue` inside a `while` loop.

## 🧪 Exercises and Quiz

The notebook includes hands-on exercises covering:

1. Printing numbers from `-5` to `5` using `range()`.
2. Iterating through a list of music genres.
3. Printing elements from a list of colors.
4. Using a `while` loop to process album playlist ratings until a rating below `6` is encountered.
5. Copying consecutive `'orange'` values from one list to another using a `while` loop.
6. Using `break` and `continue` to skip multiples of `3` and stop a loop when a number exceeds `12`.

These exercises reinforce practical use of Python loop constructs.

## 🛠️ Requirements

To run the notebook, you need:

- Python 3.x
- Jupyter Notebook or JupyterLab

You can also use VS Code with Jupyter support or Google Colab.

## 🚀 Getting Started

Clone the repository:

```bash
git clone <repository-url>
cd <repository-directory>
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
PY0101EN-3-2-Loops.ipynb
```

## 📂 Project Structure

```text
.
├── PY0101EN-3-2-Loops.ipynb
└── README.md
```

## 📖 Course Context

This notebook is part of the **Python for Data Science, AI & Development** learning material from IBM Skills Network. It focuses on Python loop constructs that are fundamental for processing collections, repeating operations, and implementing condition-based workflows.

## 👤 Authors

- **Joseph Santarcangelo**
- **Mavis Zhou** (contributor)

## 📄 License

The notebook contains IBM Skills Network educational material and is intended for learning purposes. Please refer to the original course repository for the applicable licensing and usage terms.
