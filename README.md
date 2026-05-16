## Project Overview

Library Management System is a desktop-based application developed using Java Swing (JFrame), NetBeans IDE, and MySQL Database.

This project helps manage library operations such as:

* Student Management
* Book Management
* Book Issue & Return
* Statistics Management

The system provides an easy-to-use graphical interface for librarians to manage books and students efficiently.

---

## Technologies Used

* **Programming Language:** Java
* **GUI Framework:** Java Swing (JFrame)
* **IDE:** Apache NetBeans
* **Database:** MySQL
* **JDBC Connector:** MySQL Connector/J
* **Additional Jar File:** rs2xml.jar

---

## Software Requirements

### 1. Apache NetBeans
* Download and install the Apache NetBeans IDE.
* Configure the Java Development Kit (JDK) environment.

### 2. MySQL Database
* Download and install MySQL Server (or use XAMPP/WampServer).
* Set up the database user credentials and host.

### 3. Required JAR Files
* Download and add **MySQL Connector/J** to the project libraries for database connectivity.
* Download and add **rs2xml.jar** to display SQL table records in Java JTables easily.

---

## Features

### 1. Login Page
* User authentication using username and password
* Displays error popup for incorrect login
* Opens Home Page after successful login
* Exit button to close application

#### Functionalities
* Username validation
* Password validation
* Error handling

---

### 2. Home Page
Main dashboard of the application.

#### Available Options
* New Student
* New Book
* Issue Book
* Return Book
* Statistics
* Logout

---

### 3. New Student Page
Used to add student details into the database.

#### Fields
* Student ID
* Name
* Father Name
* Course
* Branch

#### Buttons
* Save
* Close

---

### 4. New Book Page
Used to add new books into the database.

#### Fields
* Book ID
* Name
* Publisher
* Price
* Publisher Year

#### Buttons
* Save
* Close

---

### 5. Issue Book Page
Used to issue books to students.

#### Process
1. Enter Student ID
2. Enter Book ID
3. Select Issue Date
4. Select Return Date
5. Click Save

#### Validation
* Checks whether Student ID exists
* Checks whether Book ID exists
* Shows error message if invalid

---

### 6. Return Book Page
Used to return issued books.

#### Process
1. Enter Student ID
2. Enter Book ID
3. Click Search
4. View Issue Date & Due Date
5. Click Return Button

#### Validation
* Invalid IDs show error popup
* Updates return status successfully

---

### 7. Statistics Page
Displays:
* Issued Books
* Returned Books

Using JTable with database records.

---

## Database Setup

### Step 1: Create Database
```sql
CREATE DATABASE lms;
```
### Step 2: Use Database
```sql
USE lms;
```
### Step 3: Create Student Table
```sql
CREATE TABLE student(
    studentID VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100),
    fatherName VARCHAR(100),
    course VARCHAR(100),
    branch VARCHAR(100)
);
```
### Step 4:Create Book Table
```sql
CREATE TABLE book(
    bookID VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100),
    publisher VARCHAR(100),
    price VARCHAR(20),
    publisherYear VARCHAR(20)
);
```
### Step 5: Create Issue Table
```sql
CREATE TABLE issue(
    bookID VARCHAR(20),
    studentID VARCHAR(20),
    issueDate VARCHAR(50),
    dueDate VARCHAR(50),
    returnBook VARCHAR(10)
);
```
---

## How to Run the Project

### Step 1: Open Project
* Open **Apache NetBeans IDE**.
* Go to `File` -> `Open Project` and select the project folder.

### Step 2: Add Required JAR Files
To display database records and connect MySQL with Java, follow these steps to add the library files:
1. **Right-click** on the project name in NetBeans.
2. Select **Properties**.
3. Go to the **Libraries** category.
4. Click on **Add JAR/Folder**.
5. Select the following downloaded JAR files and click **OK**:
   * `mysql-connector-j.jar`
   * `rs2xml.jar`

### Step 3: Start MySQL Server
* Open **XAMPP** (or WampServer / MySQL Workbench) and start the **MySQL Server**.

### Step 4: Create Database and Tables
* Open your MySQL console or terminal and execute the SQL queries provided in the **Database Setup** section above to create the `lms` database and the required tables.

### Step 5: Run the Project
* Right-click on the project or the `Login.java` (Main) file and select **Run File** (or press `Shift + F6`).

---

## Project Structure

```text
LibraryManagementSystem/
│
├── src/
│   ├── Login.java
│   ├── Home.java
│   ├── NewStudent.java
│   ├── NewBook.java
│   ├── IssueBook.java
│   ├── ReturnBook.java
│   ├── Statistics.java
│   └── ConnectionProvider.java
│
├── library.sql
├── rs2xml.jar
├── mysql-connector-j.jar
└── README.md
```
---

## Important Java Concepts Used

* JFrame: Used for creating the graphical user interface (GUI) windows.
* JDBC Connectivity: Used to establish a connection between the Java application and the MySQL database.
* Event Handling: Handles user actions such as button clicks and switching between different windows.
* JTable: Displays database records (like issued and returned books) cleanly in a tabular format.
* ResultSet: Stores and processes the data retrieved from database SQL queries.
* SQL Queries: Executes queries for inserting, updating, and validating data.
* Exception Handling: Uses `try-catch` blocks to manage database errors and prevent application crashes.

---

## Advantages of this Project

* Beginner Friendly: Ideal for learning the core concepts of Java desktop GUI development and database interaction.
* Simple UI: Features a clean, straightforward layout that is easy for librarians to navigate.
* Easy Database Connectivity: Smooth integration with MySQL database using JDBC.
* Good Academic Project: A solid fundamental project for computer science and IT students.
* Helps Understand CRUD Operations: Clearly demonstrates how to Create, Read, Update, and Delete data in a database.

---

## Author

Developed using:
* **Java Swing**
* **MySQL**
* **NetBeans IDE**

---

## License

This project is for educational purposes only.
