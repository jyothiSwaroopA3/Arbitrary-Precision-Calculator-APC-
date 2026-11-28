# Arbitrary Precision Calculator (APC)

## Project Overview
The Arbitrary Precision Calculator (APC) is a menu-driven command-line application developed in C to perform arithmetic operations on large integers that exceed the limits of standard data types.

The project uses a **Doubly Linked List** to store and process individual digits of large numbers, enabling arithmetic calculations without depending on built-in integer size limitations.

## Features
- Addition of large numbers
- Subtraction of large numbers
- Multiplication of large numbers
- Division of large numbers
- Supports numbers beyond standard data type limits
- Uses Doubly Linked Lists for efficient digit storage and processing

## Technologies Used
- C Programming
- Doubly Linked Lists
- Pointers
- Dynamic Memory Allocation
- Data Structures
- Modular Programming

## Data Structure
**Doubly Linked List**

Each digit of a large number is stored in a separate node. Each node contains:
- Data – Stores an individual digit.
- Previous Pointer – Points to the previous node.
- Next Pointer – Points to the next node.

This structure allows traversal in both forward and backward directions during arithmetic operations.

## Concepts Learned
- Implementation of Doubly Linked Lists.
- Dynamic memory allocation and pointer manipulation.
- Performing arithmetic operations on large numbers.
- Handling carry and borrow operations.
- Modular programming and code organization.

## How to Compile and Run

Using GCC:

```bash
gcc *.c -o apc
```

Run the application:

```bash
./apc
```

## Author
**D. Jyothi Swaroop**

## GitHub Repository
[Arbitrary Precision Calculator (APC)](https://github.com/jyothiSwaroopA3/Arbitrary-Precision-Calculator-APC-)
