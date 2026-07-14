
---

# College Management System v1.0

## Goal

Build a command-line application for managing a college.

The application should allow an admin to:

* Manage Students
* Manage Courses
* Assign students to courses
* Generate reports

---

# Folder Structure

```text
college-management/
│
├── main.rb                # Entry point
│
├── student.rb             # Student class
├── course.rb              # Course class
├── report.rb              # Report class
│
├── validation.rb          # Validation module
├── data_store.rb          # Shared arrays (temporary database)
│
├── README.md
│
└── test_data.rb           # Optional dummy data
```

---

# Architecture

```text
                     main.rb
                        |
     -------------------------------------
     |                 |                |
 Student Module    Course Module    Report Module
     |                 |                |
     ---------> Shared Data <------------
```

Nobody directly manipulates another person's variables.

Everything goes through objects.

---

# Step 1 — Student Module (Developer 1)

## File

```text
student.rb
```

Class

```ruby
class Student
```

### Attributes

```text
roll_no
name
age
department
marks
attendance
scholarship
grade
```

Example

```ruby
Student.new(
  101,
  "Rahul",
  20,
  "CSE",
  89,
  92
)
```

---

## Responsibilities

Developer 1 writes methods like

```text
add_student

delete_student

find_student

update_marks

update_attendance

calculate_grade

calculate_scholarship

display_student
```

---

## Public API

This is the important part.

Your teammates are ONLY allowed to use these methods.

Example

```ruby
student.grade

student.name

student.roll_no
```

NOT

```ruby
student.@marks
```

---

# Step 2 — Course Module (Developer 2)

Creates

```text
course.rb
```

---

Class

```ruby
class Course
```

Attributes

```text
course_code

course_name

credits

faculty

students
```

Notice

```text
students
```

is NOT strings.

It stores

```text
Student objects
```

Example

```text
Course

Ruby Programming

↓

students

↓

Student Object

↓

Student Object

↓

Student Object
```

---

Methods

```text
add_student()

remove_student()

list_students()

display_course()

find_student()

total_students()
```

---

### Data Flow

Developer 2 must import

```ruby
require_relative 'student'
```

Otherwise

```ruby
Course.new
```

cannot store Student objects.

---

# Step 3 — Report Module (Developer 3)

Creates

```text
report.rb
```

Class

```ruby
class Report
```

This class NEVER creates students.

It ONLY reads.

Methods

```text
topper()

average_marks()

attendance_report()

scholarship_students()

course_report()

failed_students()

department_report()
```

---

Suppose

Developer 3 wants topper.

He asks

```text
Student List

↓

Student Object

↓

Marks

↓

Highest
```

---

# Shared Data

Someone has to store everything.

Create

```text
data_store.rb
```

Inside

```ruby
module DataStore

  STUDENTS = []

  COURSES = []

end
```

Think of this as a fake database.

Everyone uses it.

Student Module

↓

```ruby
DataStore::STUDENTS
```

Course Module

↓

```ruby
DataStore::COURSES
```

Report Module

↓

Reads both.

---

# Validation Module

```ruby
module Validation
```

Methods

```text
valid_marks?

valid_attendance?

valid_name?

valid_roll_number?

valid_course_code?
```

Nobody writes validation again.

Everyone uses

```ruby
Validation.valid_marks?
```

---

# main.rb

This is the brain.

It does NOT calculate grades.

It does NOT know how to assign students.

It simply coordinates everything.

Think of it as the receptionist.

---

Flow

```text
Start

↓

Show Menu

↓

User chooses

↓

Call Student

or

Call Course

or

Call Report

↓

Repeat
```

---

Example

```text
========= College Management =========

1 Add Student

2 Delete Student

3 Search Student

4 Add Course

5 Assign Student

6 Reports

7 Exit
```

---

User presses

```text
1
```

main.rb says

```text
Student Module

↓

add_student()
```

---

User presses

```text
4
```

main.rb says

```text
Course Module

↓

create_course()
```

---

User presses

```text
6
```

main.rb says

```text
Report Module

↓

show_reports()
```

Notice

main.rb never calculates anything.

It only delegates.

---

# Module Dependencies

```text
Student
```

depends on

```text
Validation
```

---

```text
Course
```

depends on

```text
Student

Validation
```

---

```text
Report
```

depends on

```text
Student

Course
```

---

```text
main.rb
```

depends on

Everything.

---

# Git Workflow

### Developer 1

```text
student-feature
```

Works on

```text
student.rb

validation.rb
```

---

### Developer 2

```text
course-feature
```

Works on

```text
course.rb
```

---

### Developer 3

```text
report-feature
```

Works on

```text
report.rb
```

---

After everyone finishes

Merge

↓

```text
main
```

---

# Integration Plan

## Day 1

* Create repository
* Create folder structure
* Decide class names
* Agree on method names (API)

## Day 2–3

* Developer 1: Student module
* Developer 2: Course module
* Developer 3: Report module

## Day 4

* Integrate everything into `main.rb`

## Day 5

* Test together
* Fix bugs
* Improve code

---

## One important rule (this is how real teams work)

Before anyone starts coding, **freeze the interfaces**.

For example, all three of you agree that the `Student` class will provide:

```ruby
student.name
student.roll_no
student.grade
student.display
```

and the `Course` class will provide:

```ruby
course.add_student(student)
course.remove_student(roll_no)
course.list_students
```

If everyone follows those agreed method names, each person can work independently and integration becomes much smoother. That's the same principle used in professional software development, where teams agree on APIs before implementing the internals.
