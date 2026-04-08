# Student Management System (SMS) – Documentation Lab

**Course:** Software Documentation and Development Lab  
**Topic:** Writing Effective Conceptual, Procedural, and Reference Documentation

---

## Table of Contents

1. [Task 1: Conceptual Documentation](#task-1-conceptual-documentation)
2. [Task 2: Procedural Documentation](#task-2-procedural-documentation)
3. [Task 3: Reference Documentation](#task-3-reference-documentation)
4. [Task 4: Comparison Between Documentation Types](#task-4-comparison-between-documentation-types)

---

## Task 1: Conceptual Documentation

### 1.1 Introduction

The Student Management System (SMS) is a simple software application designed to help educational institutions manage their student records. It allows authorized users to perform basic operations such as adding new students, viewing the current student list, and removing students from the system when needed.

### 1.2 Purpose of the System

The main goal of SMS is to replace manual, paper-based record keeping with a straightforward digital solution. Instead of searching through files and folders, administrators can quickly access and update student information from one place. This saves time and reduces the chance of losing or mixing up student data.

### 1.3 Key Features Overview

- **Add Student:** Allows users to enter a new student's details such as name and ID into the system.
- **View Student List:** Displays all currently registered students in an organized list.
- **Delete Student:** Removes a student's record from the system using their student ID.

### 1.4 System Users

The SMS is mainly intended for two types of users:

- **Administrators / Staff:** They are responsible for managing student records, including adding and deleting students. They have full access to all features.
- **Teachers / Instructors:** They may use the system to view the student list, but they typically do not add or delete records.

---

## Task 2: Procedural Documentation

### Procedure 1: How to Add a Student

Follow these steps to add a new student to the system:

1. Open the Student Management System application on your computer.
2. From the main menu, click on the **"Add Student"** button.
3. A form will appear. Enter the student's full name in the **"Name"** field.
4. Enter the student's unique ID number in the **"Student ID"** field.
5. Double-check the information you entered to make sure it is correct.
6. Click the **"Save"** button to add the student to the system.
7. A confirmation message will appear. The student has been added successfully.

> **Note:** Make sure the student ID is unique. The system will show an error if you try to enter an ID that already exists.

---

### Procedure 2: How to Delete a Student

Follow these steps to remove a student from the system:

1. Open the Student Management System application.
2. From the main menu, click on **"View Student List"** to see all registered students.
3. Find the student you want to delete. You can scroll through the list or use the search bar if available.
4. Click on the student's name or row to select them.
5. Click the **"Delete"** button that appears at the bottom or beside the student record.
6. A confirmation dialog will appear asking *"Are you sure you want to delete this student?"* — Click **"Yes"** to confirm.
7. The student's record will be removed from the system.

> **Note:** This action cannot be undone. Make sure you are deleting the correct student before confirming.

---

### Procedure 3: How to View the Student List

Follow these steps to browse all students currently in the system:

1. Open the Student Management System application.
2. Click on the **"View Student List"** option from the main menu.
3. A table will appear showing all registered students with their names and IDs.
4. Scroll down to see more students if the list is long.

---

## Task 3: Reference Documentation

### Function Reference

| Function / Feature | Input Parameters | Return / Output | Description |
|--------------------|-----------------|-----------------|-------------|
| `addStudent()` | name (String), studentID (String) | Success or Error message | Adds a new student record to the system. The student ID must be unique. |
| `viewStudentList()` | None | List of all students (name, ID) | Retrieves and displays all students currently stored in the system. |
| `deleteStudent()` | studentID (String) | Success or Error message | Deletes the student record that matches the given student ID. Shows error if ID not found. |
| `searchStudent()` | name or studentID (String) | Matching student record(s) | Searches for a student by name or ID and returns the matching record(s). |

### Field Descriptions

| Field Name | Data Type | Description |
|------------|-----------|-------------|
| `name` | String | The full name of the student (e.g., Ahmad Al-Hassan) |
| `studentID` | String | A unique identifier for each student (e.g., 2023001) |

### Error Messages Reference

| Error Message | Meaning |
|---------------|---------|
| `"Student ID already exists"` | You tried to add a student with an ID that is already in the system. |
| `"Student not found"` | The ID you entered for deletion or search does not match any record. |
| `"Field cannot be empty"` | You left a required field blank before saving. |

---

## Task 4: Comparison Between Documentation Types

| Aspect | Conceptual | Procedural | Reference |
|--------|-----------|------------|-----------|
| **Main Question Answered** | What is it and why does it exist? | How do I use it step by step? | What are the exact details? |
| **Target Audience** | New users, managers, or anyone needing an overview | End users performing a specific task | Developers or advanced users looking up details |
| **Level of Detail** | High-level, general overview | Medium detail, focused on steps | Very detailed, precise and specific |
| **Format Used** | Paragraphs, diagrams, and descriptions | Numbered steps and instructions | Tables, lists, and structured entries |
| **Reading Style** | Read from start to finish to understand the system | Follow along while performing the task | Look up a specific item quickly (not read fully) |
| **Content Focus** | Ideas, purpose, architecture, and features | Actions, tasks, and workflows | Functions, parameters, fields, and error codes |
| **Example in SMS** | "The SMS helps schools manage student records digitally." | "Step 1: Open the app. Step 2: Click Add Student..." | "`addStudent(name, ID)` – Adds a student to the database." |

In summary, conceptual documentation helps users understand **what** a system is, procedural documentation guides them through **how** to use it, and reference documentation gives them quick access to **technical details** when they need them. All three types work together to create complete and useful software documentation.

---
