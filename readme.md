# Arbitrary Precision Calculator (APC)

## Project Description
The Arbitrary Precision Calculator is a C-based application designed to perform arithmetic operations on very large integers that exceed the storage capacity of standard C data types such as `int`, `long`, and `long long`.

The project implements arithmetic operations using digit-by-digit computation, allowing calculations with numbers of arbitrary length.

## Features
- Addition of large numbers
- Subtraction of large numbers
- Multiplication of large numbers
- Division of large numbers
- Supports numbers beyond standard C data type limits
- Handles large integer calculations using character arrays

## Technologies Used
- **Programming Language:** C
- **Concepts:** Arrays, Strings, Pointers, Functions, Dynamic Memory Allocation
- **Compiler:** GCC
- **Platform:** Linux

## Working Principle
Unlike normal arithmetic operations that depend on built-in integer data types, this calculator processes large numbers digit by digit.

The numbers are stored as strings or character arrays, and arithmetic operations are implemented manually using mathematical algorithms.

This approach avoids integer overflow and supports calculations involving very large integers.

## Project Structure
```text
Arbitrary-Precision-Calculator/
│
├── main.c
├── apc.c
├── apc.h
├── Makefile
└── README.md
```

*Note: Update the file structure according to your actual project files.*

## Compilation
Compile the project using GCC:

```bash
make
```

Alternatively, if you do not have a Makefile:

```bash
gcc -Wall -Wextra *.c -o apc
```

## Execution

```bash
./apc
```

Follow the instructions displayed in the terminal to perform arithmetic operations.

## Learning Outcomes
- Understanding arithmetic algorithms
- Handling numbers beyond standard data type limits
- String and array manipulation in C
- Implementing mathematical operations manually
- Improving modular programming and debugging skills

## Author
**Praveen K**

## License
This project is available for educational and learning purposes.