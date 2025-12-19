Student Grade Calculator (Project-2)

This is my second Python project!
It is a program that calculates grades for multiple students based on their marks in three subjects. The program collects student information, calculates averages, determines grades with personalized comments, and displays class statistics in a formatted way.

What I Learned:

Conditional Logic: Using if/elif/else to calculate grades
Comparison Operators: To compare marks and validate input
Lists: Storing multiple students and marks
Loops: Using for and while loops to process data
Error Handling: Using try-except to validate input
Functions: Organizing code into reusable blocks

Features:

Processes multiple students
Calculates average marks
Assigns grades (A-F) with personalized comments
Displays results in a formatted summary
Shows class statistics: average, highest, lowest
Input validation for all user inputs

How to Run This Program:

Step 1: Make sure Python is installed on your computer.
Step 2: Open VS Code or any code editor and save your program as grade_calculator.py
Step 3: Create a new folder on Desktop and name it week2project
Step 4: Open Terminal or Command Prompt

Navigate to the project folder:

cd C:\Users\madan\OneDrive\Desktop\week2project


Run the program:

python grade_calculator.py
Optional: Run with sample input file:
python grade_calculator.py < test_students.txt

##Sample Output

C:\Windows\System32>cmd
C:\Windows\System32>cd C:\Users\madan\OneDrive\Desktop\week2project

C:\Users\madan\OneDrive\Desktop\week2project>python grade_calculator.py
==================================================
      STUDENT GRADE CALCULATOR
==================================================
Welcome! This program calculates grades for multiple students.

Enter number of students: 3

=== STUDENT 1 ===
Student name: John Smith
Enter marks (0-100):
Math: 85
Science: 92
English: 88

=== STUDENT 2 ===
Student name: Sarah Johnson
Enter marks (0-100):
Math: 78
Science: 81
English: 85

=== STUDENT 3 ===
Student name: Alex Brown
Enter marks (0-100):
Math: 90
Science: 95
English: 93

==================================================
            RESULTS SUMMARY
==================================================

=== STUDENT 1 ===
Name: John Smith
Marks: 85, 92, 88
Average: 88.33
Grade: B
Comment: Very Good! You are doing well.

=== STUDENT 2 ===
Name: Sarah Johnson
Marks: 78, 81, 85
Average: 81.33
Grade: B
Comment: Very Good! You are doing well.

=== STUDENT 3 ===
Name: Alex Brown
Marks: 90, 95, 93
Average: 92.67
Grade: A
Comment: Excellent! Keep up the great work!

----------------------------------------
Class Statistics
----------------------------------------
Total Students: 3
Class Average: 87.44
Highest Average: 92.67 (Alex Brown)
Lowest Average: 81.33 (Sarah Johnson)

Program execution completed successfully!
Thank you for using the Grade Calculator!

Challenges & Solutions

Challenge 1: Handling invalid marks input
Problem: Users might enter text or marks outside 0-100.
Solution: Used while loops with try-except to validate input.

Challenge 2: Formatting the results neatly
Problem: Displaying results in a readable format.
Solution: Used formatted strings with consistent spacing and labels.

Challenge 3: Calculating multiple statistics
Problem: Need to find class average, highest, lowest marks.
Solution: Used list comprehensions and Python’s built-in functions (sum(), max(), min()).

Challenge 4: Running program with test input file
Problem: Manual typing is time-consuming for multiple students.
Solution: Used < test_students.txt to feed sample inputs automatically.