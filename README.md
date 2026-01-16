# Day 5 – Map + Exception Handling

## Student Marks Manager

## Project Overview

This mini project is created to practice:
* `Map` (HashMap)
* Custom Exception
* Try–Catch
* Real-time input using Scanner

The program allows a user to:
1. Add student name and marks
2. Store data in a HashMap
3. Validate marks using custom exception
4. Display all students

---

## What Problem This Solves
In real systems:
* Data must follow rules
* Wrong input should not crash the program
* Data should be easy to search

Here:
* Student name = key
* Marks = value
* Marks must be between 0 and 100

If user enters wrong marks → system shows error, not crash.

---

## Concepts Used
### 1) Map (HashMap)
* Stores data as key–value
* One name → one marks
* If same name is added again → old marks replaced

Why HashMap?
* Fast search
* Easy to update
* Perfect for name → value type data

---

### 2) Custom Exception
We created:
`InvalidMarksException`
Why?
Because this is not a system error.
This is our business rule:
> Marks must be between 0 and 100
So when marks are wrong, we throw our own exception.


### 3) Try–Catch
Used to:
* Catch custom exception
* Show user-friendly message
* Prevent program crash

Instead of:
Program stops
We get:
“Error: Marks must be between 0 and 100”


## How Program Works
1. Program shows menu
   * Add Student
   * View Students
   * Exit
2. User selects option
3. When adding student:
   * Enter name
   * Enter marks
   * Program checks marks
   * If valid → save in HashMap
   * If invalid → show error

4. View option:
   * Prints all students from HashMap


## What I Learned
* How Map stores data using key and value
* How to replace value if same key comes
* How to create and use custom exception
* How to control wrong input using try–catch

## Interview Explanation
> “I built a Student Marks Manager using HashMap.
> I stored student name as key and marks as value.
> I created a custom exception to validate marks between 0 and 100.
> I used try–catch so that wrong input doesn’t crash the program.”




