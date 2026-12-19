# Python Diamond Pattern

## 📌 Project Description
This project prints a **diamond star pattern** using Python loops. It uses `for` loops, string multiplication, and spaces to create a symmetrical diamond shape.

## 💻 Source Code

```python
rows = 5

# Upper half of the diamond
for i in range(1, rows + 1):
    print(" " * (rows - i) + "*" * (2 * i - 1))

# Lower half of the diamond
for i in range(rows - 1, 0, -1):
    print(" " * (rows - i) + "*" * (2 * i - 1))
```

## 📤 Output

```text
    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
```

## ⚙️ Concepts Used

- **For Loop:** Repeats statements to print each row.
- **String Multiplication:** Repeats spaces and stars.
- **Range Function:** Controls the number of iterations.
- **Pattern Printing:** Creates the upper and lower halves of a diamond.
- **Symmetry:** Prints the same pattern in reverse order.

## 🧠 How It Works

### 1. Set the Number of Rows
```python
rows = 5
```
Defines the number of rows in the upper half of the diamond.

### 2. Print the Upper Half
```python
for i in range(1, rows + 1):
    print(" " * (rows - i) + "*" * (2 * i - 1))
```
- `" " * (rows - i)` adds leading spaces.
- `"*" * (2 * i - 1)` prints an odd number of stars.
- The number of stars increases with each row.

### 3. Print the Lower Half
```python
for i in range(rows - 1, 0, -1):
    print(" " * (rows - i) + "*" * (2 * i - 1))
```
- Starts from the second-last row of the upper half.
- Decreases the number of stars in each row.
- Adds spaces to maintain the diamond shape.

## 🛠️ Requirements
- Python 3.x
- Any Python IDE or code editor (VS Code, PyCharm, etc.)

## ▶️ How to Run

1. Clone this repository.
2. Open the project folder.
3. Save the code in a file named `diamond_pattern.py`.
4. Run the following command:

```bash
python diamond_pattern.py
```

## 🎯 Learning Objective
To understand Python loops, ranges, string operations, and basic pattern-printing logic.
