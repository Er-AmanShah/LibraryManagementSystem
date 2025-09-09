# 📚 Library Management System in C++

## ✅ Project Overview

The **Library Management System** is a console-based application developed in **C++**, demonstrating key **Object-Oriented Programming (OOP)** concepts such as classes, encapsulation, and file handling. The system allows admins to manage books and students, issue and return books, track due dates, calculate fines, and ensure data persistence using text files.

This project is designed to showcase real-world application development skills and is ideal for freshers preparing for technical interviews or placements.

---

## 📂 Features

### 📖 Book Management
- Add, update, delete, search, and display books.
- Store book details such as ID, title, author, and available quantity.

### 👥 Student Management
- Add, update, delete, search, and display student information.
- Track fines imposed for overdue book returns.

### 📦 Issue & Return System
- Issue books with a due date (default 7 days).
- Return books and calculate fines (₹5 per day if late).
- Track issue records persistently.

### 🔐 Role-Based Access
- **Admin Role**: Manage books, students, and issue/return functionalities.
- **Student Role**: Search books and view personal fine information.

### 💾 Data Persistence
- Uses text files (`books.txt`, `students.txt`, `issues.txt`) to store and retrieve information between sessions.

---

## 📦 Technologies Used

- **Programming Language**: C++
- **Core Concepts**: Classes, Objects, Encapsulation, Functions, Date Handling
- **File Handling**: Reading and writing data using `fstream`
- **Standard Libraries**: `<iostream>`, `<fstream>`, `<vector>`, `<ctime>`, `<iomanip>`

---

## 🛠 How to Run

### ✅ Prerequisites
- A C++ compiler such as `g++`.
- Create the necessary files in the working directory:

```bash
touch books.txt students.txt issues.txt
```
### ✅ Compile the code:

```bash
g++ library_management.cpp -o library_management
```
### ✅ Run the application:

```bash
./library_management
```

---

## 📂 File Structure

```bash
library_management/
├── library_management.cpp   # Main source code
├── books.txt                # Stores books data
├── students.txt             # Stores students data
└── issues.txt               # Stores issue-return records
```

---

## 📖 How to Use

1. Login Menu

- Choose between Admin and Student login.

2. Admin Menu

  Options available:
  
      1. Add Book
      
      2. Update Book
      
      3. Delete Book
      
      4. Search Book
      
      5. Display Books
      
      6. Add Student
      
      7. Update Student
      
      8. Delete Student
      
      9. Search Student
      
      10. Display Students
      
      11. Issue Book
      
      12. Return Book
      
      13. Exit

3. Student Menu

  Options available: 
  
      1. Search Book
      
      2. Display Books
      
      3. View My Fine
      
      4. Exit

## 📥 Data Format

### books.txt
```bash
1

The Alchemist

Paulo Coelho

5
```
### Format
  `ID`
  
  `Title`
  
  `Author`
  
  `Quantity`

---

## ✅ issues.txt

```yaml
  1 101
  2025-09-09
  2025-09-16
```

### Format:

  `BookID StudentID`
  
  `Issue Date`
  
  `Due Date`

---

## ✅ Key Concepts Demonstrated

  ✔ Class design with appropriate attributes and methods
  
  ✔ Encapsulation with private members and public interfaces
  
  ✔ File handling using `fstream` to persist data
  
  ✔ Date management using `ctime` functions
  
  ✔ Fine calculation logic for overdue books
  
  ✔ Role-based access and permissions
  
  ✔ Modular programming with separation of concerns

---

## 📂 Potential Improvements

  ✔ Implement inheritance for `User`, `Admin`, and `Student` roles
  
  ✔ Use structured formats like JSON or XML for data storage
  
  ✔ Add authentication (username and password)
  
  ✔ Integrate with a GUI framework like Qt or GTK
  
  ✔ Add error handling for invalid inputs and file corruption
  
  ✔ Include unit tests and input validation
  
  ✔ Extend the system with features like notifications or reports

---

## 🧑‍💻 Author

### Aman Shah
  Passionate about programming, C++, and solving real-world problems through software development.
