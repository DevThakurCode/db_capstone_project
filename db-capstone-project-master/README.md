Database Engineer Capstone Project
This project involved designing and implementing a database solution for the fictional Little Lemon Restaurant.
The system was built in MySQL and included a full data model with normalized tables, data population, and analysis using MySQL Workbench, Python, Jupyter Notebook, and Tableau.

The work covered:

Designing and implementing a relational database.

Creating ER diagrams and normalized schemas.

Populating the database with sample data.

Writing SQL queries, stored procedures, and prepared statements.

Building Tableau dashboards for reporting and visualization.

Task 1 – Database Design & Setup
Scenario:
Little Lemon required a robust MySQL-based system to manage operational data such as bookings, orders, menu items, customers, and staff. The database needed to handle large datasets and allow efficient retrieval.

Key Steps:

Set up a MySQL server instance.

Create an ER diagram normalized to 1NF, 2NF, and 3NF.

Implement the following core tables:

Bookings – stores booking ID, date, and table number.

Orders – stores order date, quantity, and cost.

Order Delivery Status – stores delivery date and status.

Menu – stores cuisines, starters, courses, drinks, and desserts.

Customers – stores customer names and contact details.

Staff – stores role and salary.

Verify database creation using SHOW DATABASES;.

Commit changes to Git in a new branch and push to a remote repository.

Task 2 – Querying & Optimization
Scenario:
Little Lemon needed optimized queries for retrieving data across multiple tables and summarizing order information.

Key Deliverables:

Create a virtual table (OrdersView) to display OrderID, Quantity, and Cost for orders with quantities greater than 2.

Use JOIN queries to pull data from customers, orders, menus, and menu items for orders over $150, sorted by cost.

Write a subquery to find menu items with more than two orders.

Develop stored procedures:

GetMaxQuantity – returns the highest order quantity.

CancelOrder – deletes an order based on OrderID.

Create a prepared statement GetOrderDetail with an input parameter for CustomerID.

Task 3 – Booking Management Procedures
Scenario:
The restaurant needed automated booking management, including adding, updating, and cancelling reservations.

Key Steps:

Populate the Bookings table with sample records.

Create stored procedures:

CheckBooking – checks if a table is already booked.

AddValidBooking – adds a booking only if it is available (with transaction rollback if not).

AddBooking – inserts a new booking record.

UpdateBooking – updates booking date by booking ID.

CancelBooking – removes a booking by booking ID.

Task 4 – Data Analysis in Tableau
Scenario:
Little Lemon provided an Excel file with historical order data (2019–2023) for analysis to support decision-making and improve sales.

Key Steps:

Connect Tableau to the Excel dataset and filter for U.S.-based data.

Create calculated fields for First Name, Last Name, and Profit.

Build the following visualizations:

Customers Sales Bar Chart – filtered for sales ≥ $70.

Profit Chart Line Graph – trends from 2019 to 2022.

Sales Bubble Chart – customer names, sales, and profits.

Cuisine Sales & Profits Bar Chart – Turkish, Italian, and Greek cuisines for 2020–2022.

Combine visualizations into an interactive dashboard.

Task 5 – Python Database Integration
Scenario:
To support querying and reporting, a Python-based client was developed for interacting with the MySQL database.

Key Steps:

Connect to MySQL from Python using mysql-connector-python.

List all tables in the database via SQL queries.

Run a JOIN query to retrieve names, contact details, and bill amounts for customers with orders exceeding $60.

Final Deliverables:

MySQL database schema and SQL file.

ER diagram.

Sample data for testing.

Python scripts for database operations.

Tableau workbook containing dashboards and worksheets.

