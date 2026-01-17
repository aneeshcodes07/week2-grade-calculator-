# Student Grade Calculator – Week 2 Internship Task

## Project Description
The Student Grade Calculator is a Python program developed as part of the Week 2 internship task on Control Flow and Data Structures.  
It accepts marks for multiple students, calculates averages, assigns grades with comments, and displays class statistics.

## Objectives
- Practice conditional statements (if/elif/else)
- Use lists to store and manage data
- Implement loops for repetitive tasks
- Handle invalid user input using error handling
- Apply functions for structured programming

## What I Learned
- Conditional logic for decision making
- List operations and data storage
- For and while loops
- Error handling using try-except
- Writing reusable functions in Python

## Features
- Accepts multiple student records
- Calculates average marks
- Assigns grades based on grading system
- Displays personalized comments
- Shows class statistics (average, highest, lowest)
- Validates all user inputs
- Formatted output in table format

## Technologies Used
- Python 3

## How to Run the Program
```bash
# Navigate to the project folder
cd week2-grade-calculator

# Run the program'''

## Grading System
A: 90-100 (Excellent!)
B: 80-89 (Very Good!)
C: 70-79 (Good)
D: 60-69 (Needs Improvement)
F: 0-59 (Failed - Please seek help)

Sample output:
===========================================
      STUDENT GRADE CALCULATOR
===========================================

Number of students: 3

=== STUDENT 1 ===
Name: John Smith
Math: 85
Science: 92
English: 88

=== STUDENT 2 ===
Name: Sarah Johnson
Math: 78
Science: 81
English: 85

===========================================
            RESULTS SUMMARY
===========================================
Name           | Avg | Grade | Comment
---------------+-----+-------+-----------------
John Smith     | 88.3|   B   | Very Good!
Sarah Johnson  | 81.3|   B   | Very Good!

===========================================
          CLASS STATISTICS
===========================================
Total Students: 2
Class Average: 84.8
Highest Average: 88.3 (John Smith)
Lowest Average: 81.3 (Sarah Johnson)

## Challenges & Solutions
Challenge: Handling invalid marks input

Solution: Used while loop with try-except to validate

Challenge: Formatting the results table

Solution: Used string formatting with fixed widths

Challenge: Calculating multiple statistics

Solution: Used list comprehensions and built-in functions
python grade_calculator.py
# week2-grade-calculator-
