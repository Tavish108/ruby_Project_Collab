# ruby_Project_Collab


Project Idea 1 (⭐⭐⭐⭐⭐ Recommended)
College Management System

Imagine you're building software for a college.

                    Main Program
                          |
        ------------------------------------
        |                |                 |
   Student Team      Course Team      Report Team

Now no one can finish without the others.

Member 1 (You)
Student Module

Repository

college-management/

You create

student.rb

Class

class Student

Responsibilities

Add Student
Delete Student
Search Student
Attendance
Marks
Grade
Scholarship

Uses

Classes
Objects
Arrays
Loops
Case
Hashes

Output

student = Student.new(...)

Other teammates use YOUR Student objects.

Member 2
Course Module

Creates

course.rb

Class

class Course

Responsibilities

Add Course
Course Code
Credits
Faculty
Assign Students

Example

Ruby

↓

Students

↓

Rahul

Aryan

Tavish

This person NEEDS your Student class.

Without Student class

Course module cannot work.

Member 3
Report Module

Creates

report.rb

Responsibilities

Generate

Topper

Fail Students

Average Marks

Course Wise Students

Attendance Report

Scholarship Report

He depends on BOTH

Student

Course

Data Flow

Student

↓

Course Assignment

↓

Reports

Nobody can finish alone.

Git Flow
main

|

|---- student-branch

|

|---- course-branch

|

|---- report-branch

Merge

↓

Run

main.rb
Project Structure
college-management

│

├── main.rb

├── student.rb

├── course.rb

├── report.rb

├── utils.rb

└── README.md

Modules

module Validation

For

marks validation

attendance validation

course validation

Everyone uses this module.
