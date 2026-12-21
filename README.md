# StrengthLevel+ | Password Strength Analyzer & Generator

**Stronger Passwords, Smarter Security.**

## Project Overview

StrengthLevel+ is a Java-based desktop application designed to help users evaluate password strength and generate strong random passwords. It analyzes passwords using multiple security rules, calculates a strength score, and provides feedback to help users improve their passwords.

This project demonstrates the practical implementation of Object-Oriented Programming (OOP) concepts through a modular and user-friendly application.

## Key Features

- Real-time password strength analysis
- Password strength score out of 100
- Weak, Medium, and Strong password classification
- Detailed password improvement feedback
- Random password generation (12–15 characters)
- Password visibility toggle
- Copy password to clipboard
- Common weak password detection
- Graphical User Interface (GUI)
- Console-based application mode
- Input validation and exception handling

## Password Evaluation Criteria

| Security Rule | Weight |
|---|---:|
| Password Length | 25 |
| Digit Check | 15 |
| Uppercase Letter | 15 |
| Special Character | 20 |
| Common Password Check | 25 |
| **Total Score** | **100** |

## OOP Concepts Applied

- **Encapsulation:** Protects internal data through private attributes and public getter methods.
- **Inheritance:** Allows security rule classes to inherit from the abstract PasswordRule class.
- **Polymorphism:** Enables different password rules to implement their own checking methods.
- **Abstraction:** Uses abstract classes and interfaces to separate functionality from implementation.

## Technologies Used

- Java
- Java Swing
- Java Collections Framework
- SecureRandom
- Exception Handling
- Object-Oriented Programming

## How to Run

Ensure that Java JDK is installed on your computer.

Navigate to the project directory and compile the Java source files:

```bash
javac -d out src/strengthlevel/*.java
```

Run the graphical application:

```bash
java -cp out strengthlevel.Main
```

To run the console version:

```bash
java -cp out strengthlevel.Main --console
```

## Group Members

| Name | Roll Number |
|---|---|
| Waleed Khan | 26SP-006-CY |
| M. Zaid Khan | 26SP-016-CY |
| Ahsan Ali | 26SP-008-CY |
| M. Ahmed Hussain | 26SP-017-CY |
| M. Umer Rahimtoola | 25SP-003-AI |

## Project Purpose

This project was developed as an academic Object-Oriented Programming project to demonstrate Java programming skills, software design principles, and password security awareness through a practical application.

The password strength score is a rule-based educational indicator, not a guarantee of password security.
