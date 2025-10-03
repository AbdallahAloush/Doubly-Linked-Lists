# Doubly Linked List in C

This project implements a **Doubly Linked List** in C with multiple operations, utility functions, and test cases.  
The implementation supports insertion, copying, concatenation, palindrome checks, equality checks, difference calculation, and more.

---

## 📂 Project Structure
```
.
|-- doubly_linked_list.c    # Source code
`-- README.md               # Project documentation
```

---

## ✨ Features
- **Initialization** of an empty list.
- **Insertions**:
  - At the head
  - At the tail
- **Conversions**:
  - Array → Doubly Linked List
- **Utility Functions**:
  - Destroy (free memory)
  - Copy
  - Concatenate
  - Difference between two lists
  - Get list length
  - Check if sum of first half == sum of second half
  - Palindrome check
  - Equality check
- **Print**:
  - Forward traversal
  - Backward traversal
- **Test Functions**:
  - Concatenation scenarios
  - Palindrome detection
  - Equality check
  - Difference between lists
  - Sum comparison

---

## ▶️ Compilation & Execution

### Compile
```bash
gcc main.c -o dll
```

### Run
```bash
./dll
```

---

## 🧪 Example Output (shortened)
```
List1
=====
List =         0  1  2  3  4  5  6
Reverse List = 6  5  4  3  2  1  0
List Length = 7
List isPalindrome = 0
...................................................

START testPalindrome

List5
=====
List =         0  1  2  3  4  5  6  5  4  3  2  1  0
Reverse List = 0  1  2  3  4  5  6  5  4  3  2  1  0
List Length = 13
List isPalindrome = 1
```

---

## 🚀 Possible Improvements
- Implement **delete operations** (from head, tail, or by value).
- Add **sorting** functions.
- Add **search** function for values.
- Provide a proper **menu-driven interface** for user input.
- Improve **memory management** by freeing all lists in test cases.

---

## 🛠️ Requirements
- A C compiler (e.g., GCC)
- Linux, macOS, or Windows with `gcc`

---

> README.md is generated using chatGPT