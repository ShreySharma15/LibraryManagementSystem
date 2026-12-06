![Library Management System original project banner](docs/assets/banner.svg)

# Library Management System

A Java/JDBC console exercise for adding, listing, issuing and returning library books.

![Java](docs/assets/badges/java.svg) ![MySQL](docs/assets/badges/mysql.svg)

![Library Management System source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*


A console JDBC exercise for adding, listing, issuing and returning books.
Each row in `books` represents one lendable copy; availability is a boolean.

## Local database setup

Use a new local MySQL database and a dedicated account. The following schema
matches the columns queried by `LibraryManagement.java`. It is a setup example,
not a migration to run against an existing database.

```sql
CREATE DATABASE librarydb;
USE librarydb;

CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100),
    author VARCHAR(100),
    available BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE issued_books (
    issue_id INT AUTO_INCREMENT PRIMARY KEY,
    book_id INT,
    issued_to VARCHAR(100),
    issue_date DATE,
    return_date DATE NULL
);
```

## Configure and run

Requirements: a JDK with `javac` and `java` on PATH, MySQL, and the bundled
`mysql-connector-j-9.4.0.jar`. No database credentials are embedded in source.
`.env.example` lists the supported variables; Java does **not** load `.env` files
automatically. Set the process environment before starting the application.

Windows PowerShell, from the repository root:

```powershell
$env:LIBRARY_DB_URL = 'jdbc:mysql://localhost:3306/librarydb'
$env:LIBRARY_DB_USER = 'your_local_user'
$env:LIBRARY_DB_PASSWORD = 'replace_with_local_password'
javac -encoding UTF-8 -d build LibraryManagement.java
java -cp "build;mysql-connector-j-9.4.0.jar" LibraryManagement
```

On macOS/Linux, export the same variables and use `:` as the classpath separator:

```sh
export LIBRARY_DB_URL='jdbc:mysql://localhost:3306/librarydb'
export LIBRARY_DB_USER='your_local_user'
export LIBRARY_DB_PASSWORD='replace_with_local_password'
javac -encoding UTF-8 -d build LibraryManagement.java
java -cp 'build:mysql-connector-j-9.4.0.jar' LibraryManagement
```

The URL defaults to the local `librarydb` URL above. User and password must be
provided; missing configuration exits before opening a database connection.
Replace the example values privately. Run once per terminal session or use your
own local environment manager. Keep local settings out of Git.

The menu accepts choices 1–5; choose 5 to exit. Issuing/returning uses multiple
SQL statements without an explicit transaction. This educational application
does not claim safe concurrent circulation or production readiness.


Java source/configuration externalization from Phase 2 is preserved. No database schema, rules or credentials were changed or tested for this documentation work.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
