# Python-for-Database-MariaDB-Project

This project demonstrates how to use Python to interact with a MariaDB database. The program reads data from a CSV file, loads it into a Pandas DataFrame, creates a MariaDB database and table, imports the data into the database, and executes SQL queries to extract meaningful information.

Objectives
Read a CSV file into Python using Pandas.
Convert the CSV data into a DataFrame.
Connect to a MariaDB database using Python.
Create a database named Organisation.
Create a table named MEMBERSHIP.
Import CSV data into the database.
Execute SQL queries to analyze membership and payment information.
Technologies Used
Python
Pandas
MariaDB
SQL
Features
1. Load CSV Data
Reads the people_table2.csv file.
Stores the data in a Pandas DataFrame.
Displays the first three rows of the dataset.
2. Database Creation
Connects to the MariaDB server.
Creates the Organisation database if it does not already exist.
Creates the MEMBERSHIP table.
3. Data Import
Iterates through the DataFrame records.
Inserts the data into the MEMBERSHIP table.
4. SQL Analysis

The program executes the following queries:

Count the number of GOLD, SILVER, and BRONZE members.
Count the number of appointments per month.
Calculate the total payment received each month.
Retrieve all SILVER members with appointments in February, July, and October.
Retrieve all Female GOLD members with appointments in November and December, ordered by appointment month in descending order.
