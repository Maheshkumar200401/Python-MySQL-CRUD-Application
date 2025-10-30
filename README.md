Python MySQL CRUD Application

This project is a Command-Line CRUD (Create, Read, Update, Delete) application built using Python and MySQL.
It allows users to manage data records — including name, age, address, contact, and mail — directly through the terminal.

📋 Features

✅ Insert Record – Add new user data into the MySQL database.

📄 View Records – Display all records in a neatly formatted table using the tabulate module.

✏️ Update Record – Modify specific fields (Name, Age, Address, Contact, or Mail) for any record by its ID.

❌ Delete Record – Remove a specific record from the database using the record ID.

💾 Persistent Storage – Data is stored permanently in a MySQL database.

⚙️ Requirements

Make sure you have the following installed before running the program:

🧰 Software

Python 3.x

MySQL Server (e.g., XAMPP, WAMP, or standalone MySQL)

MySQL Connector for Python

Tabulate (for table formatting in console)

📦 Install Required Packages

Run the following commands in your terminal:

pip install mysql-connector-python
pip install tabulate

🗄️ Database Setup

Open your MySQL command prompt or phpMyAdmin.

Create a new database (for example):

CREATE DATABASE mydatabase;


Switch to the new database:

USE mydatabase;


Create a table named data:

CREATE TABLE data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    address VARCHAR(100),
    contact VARCHAR(15),
    mail VARCHAR(50)
);


In your Python file, update the connection line:

con = mysql.connector.connect(
    host="localhost",
    user="root",
    password="yourpassword",
    database="mydatabase"
)

🚀 How to Run

Save the script as main.py.

Open your terminal or command prompt in the script folder.

Run the program:

python main.py


You’ll see a menu like this:

1. Insert Record
2. Select Record
3. Update Record
4. Delete Record
5. Exit


Enter the corresponding number to perform an operation.

💡 Example Usage
➕ Insert Record
Enter Name : Mahesh
Enter Age : 22
Enter Address : Coimbatore
Enter Contact : 9876543210
Enter Mail : mahesh@gmail.com
Record Insert Successfully

📋 Select Record
  ID  NAME    AGE  ADDRESS      CONTACT      MAIL
----  ------- ---- ------------- ------------ ------------------
  1   Mahesh   22   Coimbatore   9876543210  mahesh@gmail.com

✏️ Update Record
Which field you want to update? : 2
Enter Your ID: 1
Enter Your Age: 23
Update Successfully

❌ Delete Record
Enter Your ID: 1
Record Deleted Successfully...!!!

🧠 Concepts Used

Python Functions

MySQL Database Connection

Parameterized Queries (to prevent SQL injection)

Tabulate for Data Formatting

Menu-driven Command Line Interface