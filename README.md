# Bash Database Management System (DBMS)

A simple **Database Management System (DBMS)** implemented using **Bash scripting**. This project simulates the basic functionality of a database management system 
through a menu-driven command-line interface.

Users can register and log in, create and manage databases, create tables, define columns and constraints, and perform basic CRUD operations 
(Insert, Select, Update, and Delete).

The project uses the Linux file system to store databases, tables, metadata, and records instead of using a traditional database engine.

## Project Overview

The project is organized into separate Bash scripts, with each script responsible for a specific operation.

The system follows a hierarchical storage structure:

**User → Database → Table → Metadata and Data**

Each user has a separate directory containing their databases. Each database contains its own table directories, and each table has two main files:

- `meta_data.txt`: Stores the table structure.
- `data.txt`: Stores the actual records.
---

## Features

### User Authentication
- Register a new account.
- Log in using username and password.
- Delete an existing account.
- Validate required input fields.
- Confirm account deletion before execution.

### Database Management
- Create a new database.
- List all databases belonging to the logged-in user.
- Connect to an existing database.
- Drop an existing database with confirmation.

### Table Management
- Create tables inside the connected database.
- Define column names and data types.
- Assign constraints to columns.
- Require a primary key for every table.
- List tables and display their metadata.
- Drop tables.

### Data Manipulation
- Insert new records.
- Automatically generate integer primary keys when left empty.
- Select all records.
- Select a specific record using its primary key.
- Search for records using a column name and value.
- Count the total number of records.
- Update a specific column in a record using its primary key.
- Delete one record using its primary key.
- Delete all records from a table.

---
## Project Structure

```text
Bash_Database_Management_System/
│
├── auth.txt
├── register.txt
├── login.txt
├── Del_Acc.txt
│
├── main_menu.txt
├── create_db.txt
├── list_db.txt
├── connect_db.txt
├── drop_db.txt
│
├── table_menu.txt
├── add_table.txt
├── list_tb.txt
├── drop_tb.txt
│
├── insert_to_tb.txt
├── select_from_tb.txt
├── update_tb.txt
├── del_from_tb.txt
│
├── passwords.txt
│
└── users/
    └── username/
        └── databases/
            └── database_name/
                └── table_name/
                    ├── meta_data.txt
                    └── data.txt
```

**Note:** The `users/` directory and its contents are created dynamically when users register and create databases and tables.
The `passwords.txt` file stores account credentials.

### Script Responsibilities

| File | Responsibility |
|---|---|
| `auth.txt` | Main authentication menu |
| `register.txt` | Register new users |
| `login.txt` | Authenticate users and open the main menu |
| `Del_Acc.txt` | Delete user accounts |
| `main_menu.txt` | Display database management options |
| `create_db.txt` | Create databases |
| `list_db.txt` | Display available databases |
| `connect_db.txt` | Connect to a database |
| `drop_db.txt` | Delete databases |
| `table_menu.txt` | Display table management options |
| `add_table.txt` | Create tables and define their structure |
| `list_tb.txt` | List tables and display metadata |
| `drop_tb.txt` | Delete tables |
| `insert_to_tb.txt` | Insert records |
| `select_from_tb.txt` | Retrieve and search records |
| `update_tb.txt` | Update records |
| `del_from_tb.txt` | Delete records |

---

## How the Project Works

### 1. User Authentication

When the application starts, the user is presented with an authentication menu.

Available operations:

- **Register:** Creates a new user account.
- **Login:** Checks the entered username and password against the stored credentials.
- **Delete Account:** Removes the account after confirming the deletion.
- **Exit:** Closes the application.

After successful login, the system creates or accesses the user's database directory and opens the main database menu.

Each user's databases are stored separately.

### 2. Database Management

After logging in, the user can manage their databases.

**Create Database**
- Requests a database name.
- Validates the name using a regular expression.
- Checks whether the database already exists.
- Creates the database directory.

Database names must start with a letter and can contain letters, numbers, and underscores.

**List Databases**

Displays all databases belonging to the logged-in user.

**Connect to Database**

Checks whether the requested database exists, then changes the working directory to that database and opens the table management menu.

**Drop Database**

Deletes the selected database after user confirmation. The system checks whether the removal operation succeeds.

### 3. Table Management

Inside a connected database, users can manage tables.

**Create Table**

The user enters a table name and specifies the number of columns.

For each column, the system asks for:

1. Column name.
2. Data type (`integer` or `string`).
3. Constraint (`Primary_key`, `Unique`, `Not_Null`, or `None`).

The table must have a primary key. The system prevents assigning more than one primary key.

After the table structure is defined, it is saved in `meta_data.txt`, while `data.txt` is created to store records.

**List Tables**

Displays the available tables in the connected database, along with their metadata when available.

**Drop Table**

Deletes a selected table directory and its contents after checking the deletion result.

### 4. Insert Operation

The Insert operation adds new records to an existing table.

The system:

1. Reads the table metadata.
2. Gets the values required for each column.
3. Validates values according to their data types.
4. Checks primary key and unique constraints.
5. Prevents empty values in required columns.
6. Stores optional empty values as `null`.
7. Automatically generates an integer primary key if the user leaves it empty.
8. Saves the new record in `data.txt`.

Records are stored as pipe-separated values.

Example:

```text
1|Yara|20
2|Ahmed|22
3|Mona|21
```

### 5. Select Operation

The Select operation retrieves records from a table.

It provides the following options:

**Select All Rows**

Displays all records in the table along with the column names.

**Select One Row By PK**

Retrieves a specific record using its primary key.

**Search By Column Value**

Allows the user to enter a column name and a value to search for matching records.

**Show Count Rows**

Displays the total number of records stored in the table.

### 6. Update Operation

The Update operation modifies a specific column in an existing record.

The user:

1. Enters the primary key of the record to update.
2. The system searches for the matching record.
3. Displays the column names and the selected record.
4. Requests the column name to update.
5. Requests the new value.
6. Validates the new value based on its data type and constraints.
7. Checks `Primary_key` and `Unique` constraints to prevent duplicates.
8. Writes the updated data to a temporary file.
9. Replaces the original `data.txt` file after successful processing.

The update operation targets one record using its primary key.

### 7. Delete Operation

The Delete operation provides two options:

**Delete One Row**

- Requests the primary key of the record.
- Searches for the matching record.
- Removes the record if it exists.
- Displays a message if the primary key is not found.

**Delete All Rows**

Removes all records from the table while preserving the table structure and metadata.

---

## Data Storage Structure

The project uses directories and text files to represent databases and tables.

For example:

```text
users/
└── yara/
    └── databases/
        └── university/
            ├── students/
            │   ├── meta_data.txt
            │   └── data.txt
            │
            └── courses/
                ├── meta_data.txt
                └── data.txt
```

### Metadata File

The `meta_data.txt` file stores the structure of each table.

Each line represents one column and follows this format:

```text
column_name:data_type:constraint
```

Example:

```text
id:integer:Primary_key
name:string:Not_Null
age:integer:None
email:string:Unique
```

This represents a `students` table with four columns.

### Data File

The `data.txt` file stores the actual records.

Values are separated by the pipe character (`|`), and each line represents one record.

Example:

```text
1|Yara|20|yara@example.com
2|Ahmed|22|ahmed@example.com
3|Mona|21|mona@example.com
```

The order of values in each record matches the order of columns in `meta_data.txt`.

Empty optional values are represented using `null`.

---

## Supported Data Types

| Data Type | Description | Validation |
|---|---|---|
| `integer` | Stores numeric integer values | Digits only |
| `string` | Stores text values | Must start with a letter, followed by letters or digits |

The pipe character (`|`) is reserved as the field separator and cannot be used inside stored values.

## Supported Constraints

| Constraint | Description |
|---|---|
| `Primary_key` | Identifies each record uniquely and cannot be empty |
| `Unique` | Prevents duplicate non-empty values in a column |
| `Not_Null` | Prevents empty values |
| `None` | Allows optional values, represented as `null` when empty |

Each table must contain one primary key.

---

## Input Validation

The system includes several validation checks to maintain data consistency and prevent invalid operations.

Examples include:

- Checking for empty usernames, passwords, table names, and database names where required.
- Validating database and table names using regular expressions.
- Checking whether databases and tables exist before accessing them.
- Checking for the existence of metadata and data files.
- Validating inserted and updated values according to their data types.
- Preventing duplicate primary key and unique values.
- Preventing empty values in primary key and `Not_Null` columns.
- Checking command success or failure during important file and directory operations.
---

## Author

**Yara Ahmed Fathi**

Computer Science Student | Data Science ITI Student
---
