# 👮‍♂️ Flake8 Guide: The Code Police

## 🧐 What is Flake8?
**Flake8** is a command-line utility for checking Python code against coding style conventions. It is a "wrapper" that combines three tools into one:
1.  **PyFlakes:** Checks for logical errors (e.g., using a variable before defining it).
2.  **pycodestyle:** Checks for style violations (PEP 8 compliance).
3.  **McCabe:** Checks for code complexity (Cyclomatic complexity).

In short: **It ensures your code is clean, readable, and professional.**

---

## 📜 The Law: PEP 8
Flake8 enforces **PEP 8** (Python Enhancement Proposal 8), which is the official style guide for Python code.
* **Philosophy:** "Code is read much more often than it is written."
* **Goal:** A developer in Morocco should be able to read code written by a developer in Japan without friction.

---

## 🛠️ Installation & Usage

### 1. Installation
If it's not installed on your system, use pip:
```bash
pip install flake8
```
### 2. How to Run it
* **Check a specific file:**
```bash
flake8 my_script.py
```
* **Check the current directory (and subdirectories):**
```bash
flake8 .
```

### 3. Understanding the Output
When Flake8 finds an error, it prints a line like this:
```bash
./ex00/file.py:15:4: E225 missing whitespace around operator
```

* `./ex00/file.py`: The file containing the error.

* `15`: The Line number.

* `4`: The Column number (character position).

* `E225`: The Error Code (The ID of the violation).

* `missing...`: Description of the error.

## 🚨 Most Common Error Codes (Cheat Sheet)

You will encounter these frequently during the Piscine. Here is how to fix them:

### 🧱 Structure & Indentation (E1, E3, W1)

| Code | Error Message | The Fix |
| :--- | :--- | :--- |
| **E111** | indentation is not a multiple of 4 | Always use **4 spaces** for indentation. Do not use 2 or 3. |
| **E112** | expected an indented block | You wrote `if x:` or `def func():` but didn't put anything inside. |
| **W191** | indentation contains tabs | **Never use Tab keys**. Configure your editor to convert Tabs to Spaces. |
| **E302** | expected 2 blank lines | put **2 empty lines** before defining a function (`def`). |
| **E305** | expected 2 blank lines after class/def | put **2 empty lines** after a function definition if code follows it. |

### ↔️ Whitespace & Formatting (E2, W2)

| Code | Error Message | The Fix |
| :--- | :--- | :--- |
| **E225** | missing whitespace around operator | `x=1` ❌ → `x = 1`✅ |
| **E231** | missing whitespace after ',' | `print(a,b)` ❌ → `print(a, b)` ✅ |
| **E203** | whitespace before ':' | `if x == 5 :` ❌ → `if x == 5:` ✅ |
| **W291** | trailing whitespace | You have invisible spaces at the end of a line. Delete them. |
| **W292** | no newline at end of file | Your file must end with one empty line. |

### 📏 Line Length (E5)

| Code | Error Message | The Fix |
| :--- | :--- | :--- |
| **E501** | line too long (85 > 79 characters) | Your line is too long. Break it into multiple lines using parentheses `()` or check if your logic can be simplified. |

## 💡 Pro Tips for 42 / Piscine

### 1. VS Code Integration:
* Install the "Python" extension by Microsoft.
* Enable linting in settings (`Ctrl+,` -> search "Linting" -> Enable Flake8).
* This will underline errors in red **while you type**, saving you time.

### 2. The "Newline at End of File" Trap:
* In C, this was often a warning. In Python with Flake8 (W292), it's an error. Ensure your cursor can go one line below your last character.

### 3. Do NOT Ignore Errors:
* Technically, you can ignore errors using `# noqa`, but in an evaluation context (Defense), this is usually considered cheating or bad practice. Fix the code, don't hide the warning.

## 🧼 Example: Before vs. After

### ❌ Bad Code (Flake8 Nightmare)
```python
def my_function(x,y):
 print("hello")
 x=x+1
return x # E111, E231, E225, E302, W291...
```
### ✅ Good Code (Flake8 Clean)
```python
def my_function(x, y):
    print("hello")
    x = x + 1
    return x
# (Empty line here)
```
*Reference guide created for Day 00 compliance.*
