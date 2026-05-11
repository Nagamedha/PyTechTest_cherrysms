# PyTechTest CherrySMS

Python solution for the PyTechTest terminal-pattern assignments.

## Project Overview

This project contains five Python implementations of the `rush(x, y)` function.  
Each function prints a specific character-based rectangle pattern in the terminal based on the given width `x` and height `y`.

The evaluator will provide its own `main.py` file, so this repository only includes the required `rush.py` files.

## Repository Structure

```text
PyTechTest_cherrysms/
├── rush-1-1/
│   └── rush.py
├── rush-1-2/
│   └── rush.py
├── rush-1-3/
│   └── rush.py
├── rush-1-4/
│   └── rush.py
├── rush-1-5/
│   └── rush.py
├── .gitignore
└── README.md
```

## Assignments

### Assignment 1

Directory:

```text
rush-1-1/
```

Pattern uses:

```text
o - |
```

### Assignment 2

Directory:

```text
rush-1-2/
```

Pattern uses:

```text
/ \ *
```

### Assignment 3

Directory:

```text
rush-1-3/
```

Pattern uses:

```text
A B C
```

### Assignment 4

Directory:

```text
rush-1-4/
```

Pattern uses:

```text
A B C
```

### Assignment 5

Directory:

```text
rush-1-5/
```

Pattern uses:

```text
A B C
```

## Function Format

Each `rush.py` file contains a function with this format:

```python
def rush(x, y):
    # implementation
```

The function prints the required pattern directly to the terminal.

## Invalid Input Handling

If `x <= 0` or `y <= 0`, the function prints the following message to standard error:

```text
Invalid size
```

## Local Testing

A local `main.py` file may be created for testing, for example:

```python
from rush import rush

rush(5, 3)
```

However, `main.py` is not included in this repository because the evaluator will provide its own main file.

## Submission Notes

This repository intentionally excludes:

```text
main.py
__pycache__/
*.pyc
temporary files
cache files
binary files
```

Only the required source files are included for evaluation.
