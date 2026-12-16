# Java Hash Functions

## Overview
This project demonstrates the implementation of different hashing techniques using Java. Hash functions are used to convert keys into numerical values that can be used as indexes in a hash table.

The project covers five common hashing methods and shows how they work through simple examples.

## Implemented Hash Functions

1. **Division Method:** Uses the modulo operator (%) to calculate the hash index.
2. **Mid-Square Method:** Squares the key and extracts the middle two digits.
3. **Folding Method:** Divides the key into smaller parts and adds them together.
4. **Multiplication Method:** Uses a constant value (A = 0.618) to calculate the hash value.
5. **Digit Extraction Method:** Selects specific digits from a key to generate a hash value.

## Technologies Used
- Java
- VS Code
- Object-Oriented Programming Basics

## Project Structure

```text
HashFunctions/
│
├── HashFunctions.java
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open the project in VS Code.
3. Open the terminal.
4. Compile the Java file:

```bash
javac HashFunctions.java
```

5. Run the program:

```bash
java HashFunctions
```

## Sample Output

```text
--- Division (m = 7) ---
50 -> 1
64 -> 1
23 -> 2
90 -> 6

--- Mid-square ---
123 -> 51
456 -> 93

--- Hash Table ---
Key | Division | Mid-square | Multiplication
25 | 12 | 62 | 5
48 | 9 | 30 | 6
73 | 8 | 32 | 0
106 | 2 | 23 | 7
```

## Learning Objectives

- Understand different hashing techniques.
- Learn how hash values are calculated.
- Practice string manipulation in Java.
- Understand how keys are converted into hash table indexes.
- Develop problem-solving skills using Java methods and loops.

## Author
Mariha Qaiser

## License
This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
