# Grocery Store Management System (GSMS)

## Overview
The *Grocery Store Management System (GSMS)* is a Java-based application designed to manage operations in a grocery store. It features separate modules for administrators, customers, and suppliers, providing easy navigation and efficient control through its graphical user interface (GUI).

## Features
- *Admin Module*: Inventory management, staff management, sales tracking
- *Customer Module*: Browse products, place orders, manage cart
- *Supplier Module*: Handle supply requests, update inventory
- *Role-Based Authentication*: Secure login for Admin, Customer, Supplier
- *GUI Dashboard*: Intuitive interfaces using Java Swing

## Technologies Used
- *Java (OOP)*
- *Java Swing (GUI)*
- *JDBC/MySQL* or *file storage* (update based on your actual back-end)
- *Git* (for version control)

## Project Structure

src/
└── view/
    ├── index.java           # Main entry point (dashboard)
    ├── admin_login.java     # Admin login interface
    ├── customer_login.java  # Customer login interface
    ├── supplier_login.java  # Supplier login interface
    └── ...                  # Supporting files and modules

## How to Run

1. *Clone the repository:*
   
   git clone https://github.com/pavankumar1815/grocerymanagementsystem.git
   
2. *Navigate to the project directory:*
   
   cd grocerymanagementsystem
   
3. *Compile and run the main file:*
   
   javac view/index.java
   java view.index
   
   (Update class/file names if your main class is different)



## Contribution
Open to pull requests. For significant changes, please create an issue to discuss what you want to change first.

## License
This project is released under the MIT License.

