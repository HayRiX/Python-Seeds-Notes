# 📘 Python Piscine: Basics & Cheatsheet

## 1. What is Python?
Python is a **High-Level**, **Interpreted** programming language. It was designed to be highly readable (often reading like English) and focuses on developer productivity (writing less code to do more).
* **Philosophy:** Code readibility is a primary focus.
* [cite_start]**Origin:** Named after *Monty Python's Flying Circus*[cite: 14].

## 2. Comparison: Python vs. C/C++
Coming from a C/C++ background (common in 42), here are the key differences:

| Feature | C / C++ | Python |
| :--- | :--- | :--- |
| **Nature** | **Low-Level**: Close to hardware. | **High-Level**: Abstracts hardware details. |
| **Execution** | **Compiled**: Translates directly to Machine Code. | **Interpreted**: Translates to Bytecode, then executed by PVM. |
| **Memory** | **Manual**: You manage `malloc` and `free`. | **Automatic**: A "Garbage Collector" handles memory cleanup. |
| **Typing** | **Static**: Must declare types (`int x`). | **Dynamic**: Python infers types (`x = 5`). |
| **OOP** | **C++**: Hybrid; basic types (int) are not objects. | **Python**: **Everything is an Object** (even numbers & functions). |
| **Syntax** | Uses braces `{}` and semicolons `;`. | Uses **Indentation** and newlines. |

## 3. The Code Journey (How Python Works)
Python is not just a simple line-by-line reader. It uses a two-step process to ensure structural integrity before running:

1.  **Compilation Phase:**
    * The program reads the entire Source Code (`.py`).
    * It checks for **Syntax Errors**.
    * If correct, it compiles the code into an intermediate language called **Bytecode**.
    * *Rule:* If there is a Syntax Error anywhere (even the last line), no Bytecode is generated, and **nothing runs**.

2.  **Execution Phase:**
    * The **PVM** receives the Bytecode.
    * It executes instructions line-by-line (converting them to CPU instructions).

## 4. Under the Hood: Terminology

* **`python3`**:
    * The executable program installed on your system (e.g., Ubuntu).
    * [cite_start]It is the entry point that triggers the compilation and starts the PVM[cite: 82].
    * *Command:* `python3 main.py`

* **Bytecode**:
    * The "Intermediate Language" of Python (specific to Python, not the CPU).
    * Stored temporarily (often in `__pycache__`).
    * **Advantage:** Faster for the machine to read than source code, and portable across OSs.

* **PVM (Python Virtual Machine)**:
    * The "Engine" or heartbeat of Python.
    * A software program that simulates a computer. It reads Bytecode and executes the actual commands on your physical CPU.

## 5. Core Syntax Rules

* **Indentation is Law:**
    * Python does not use `{}` to define blocks (functions, loops, if-statements).
    * It uses **Indentation** (whitespace/tabs).
    * Incorrect indentation causes an `IndentationError`.
* **Variables:**
    * No type declaration required. A variable is just a "label" or "name" pointing to an object in memory.
* **Strictness (`flake8`):**
    * [cite_start]While Python is flexible, the community (and this project) enforces strict formatting standards via tools like `flake8`[cite: 88].
