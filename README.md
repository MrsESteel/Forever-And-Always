# Forever-And-Always
Budget Planning
# Wedding Planning & Budget Management Application

#### Video Demo: https://youtu.be/yywVT_dVW5Y
## Description

The Forever & Always Budget & Planning  is a Python-based program designed to help users organize and manage financial aspects of wedding planning. Weddings often involve multiple expenses across different categories such as venues, catering, attire, decorations, and photography. Without proper tracking, it can be easy to lose sight of overall spending. This application provides a simple and effective way to record expenses, store them for future use, and view a summary of total wedding costs.

The program is executed through a command-line interface and presents users with a menu-driven system. Users can add wedding expenses by entering the cost, category, description, and date of the expense. The application validates user input to ensure accuracy and prevents invalid data from being saved. All expense data is stored in a CSV file, allowing information to persist even after the program is closed. Users can also view a budget summary that calculates the total amount spent on the wedding so far.

This project was developed as a final term project to demonstrate proficiency in Python programming concepts, including data manipulation, control structures, object-oriented programming (OOP), error handling, file handling, and the use of Python libraries.

## Project Files

- **TermProject.py**  
  This is the main Python file that contains the full implementation of the wedding planning application. It includes the main program loop, user interaction menu, class definitions, and functions for adding, saving, loading, and summarizing wedding expenses.

- **wedding_expenses.csv**  
  This file is automatically created by the program and is used to store all wedding expense records. Each row represents a single expense, including the amount, category, description, and date.

- **requirements.txt**  
  This file lists any required libraries used by the project. The program primarily relies on Python’s built-in libraries, making it lightweight and easy to run.

- **README.md**  
  This documentation file explains the purpose of the project, how it works, and the design decisions made during development.

## Design Decisions

One of the key design decisions was the use of object-oriented programming. The `WeddingExpense` class was created to represent individual wedding expenses. This approach improves code organization and makes it easier to extend the application in the future, such as adding vendors or task tracking.

File handling was implemented using CSV files because they are simple, human-readable, and supported by Python’s built-in `csv` module. This allows users to store their data without needing a database.

Error handling was added using `try` and `except` blocks to ensure the program does not crash due to invalid user input or missing files. For example, the program checks that expense amounts are numeric and that dates follow the correct format.

## Future Improvements

With additional development time, the application could be expanded to include features such as wedding task checklists, guest list management, vendor contact tracking, and visual budget charts. A graphical user interface (GUI) could also improve usability.

Overall, this project demonstrates a practical application of Python programming concepts in a real-world scenario.
