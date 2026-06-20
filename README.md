<div align="center">

# ⚖️ Casiac

**A case-management desktop application for lawyers to handle clients and cases.**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-JDK%2011-orange.svg)](https://www.oracle.com/java/)
[![MS SQL Server](https://img.shields.io/badge/Database-MS%20SQL%20Server-CC2927.svg)](https://www.microsoft.com/sql-server)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/parvez-ahammed/casiac/pulls)

</div>

---

## 📖 Overview

Casiac is a Java Swing desktop application that helps an advocate (lawyer) manage their
practice end to end. The advocate can keep track of clients, cases and their past records,
including payment information, notes, tasks and case documents.

The application has a single role — **Advocate** — who has access to everything in the system.

**Design patterns used**

- **DAO pattern** for database operations (one DAO per entity, behind interfaces)
- **MVC pattern** for separating UI, model and data access

---

## ✨ Features

- 👤 **Advocate login** with password encryption/decryption
- 🧑‍💼 **Client management** — add, find and list clients
- 📁 **Case management** — create cases, browse them by category and location, archive cases and view active cases
- 💰 **Payment tracking** — record payments, view all/pending payments and compute revenue
- 📝 **Notes & tasks** attached to cases and clients
- 📎 **Document handling** for case files
- 🖥️ **Dashboard** with a splash screen and a central main dashboard

---

## 🚀 Tech Stack

| Layer        | Technology                                                        |
| ------------ | ----------------------------------------------------------------- |
| Language     | Java (JDK 11)                                                      |
| UI           | Java Swing (built with the Apache NetBeans GUI builder, `.form`)   |
| Database     | Microsoft SQL Server                                              |
| Connectivity | JDBC (`mssql-jdbc` / `sqljdbc4` driver)                            |
| Build / IDE  | Apache NetBeans IDE (Ant `build.xml` project)                      |

---

## 📦 Getting Started

### Prerequisites

- **JDK 11**
- **Apache NetBeans IDE** (the project ships as a NetBeans/Ant project)
- **Microsoft SQL Server** with the `sa` account enabled
- **JDBC driver** — `mssql-jdbc` (e.g. `mssql-jdbc-11.2.3.jre8.jar`) or `sqljdbc4.jar`

### 1. Set up the database

The SQL scripts under [`SQL_QUERIES/`](SQL_QUERIES) create the `ProjectDB` database and all
tables, and seed sample data. Run them in SQL Server (start with `ADVOCATE.sql`, which issues
`CREATE DATABASE ProjectDB`, then run the remaining scripts for the other entities):

```
ADVOCATE.sql   -- creates ProjectDB + Advocate table (run first)
CLIENTS.SQL
PAYMENT.SQL
CASE.SQL
NOTE.SQL
TASKS.sql
DOCUMENTS.SQL
```

### 2. Configure the SQL Server connection

The app connects over JDBC using a URL built from server/port/database/credentials. A working
reference is documented in [`SQL CONNECTION CHECK/readme.md`](SQL%20CONNECTION%20CHECK/readme.md):

```java
String port = "1433";              // TCP port from SQL Server Network Configuration
String server = "localhost";       // running locally
String databaseName = "ProjectDB"; // the database created from the SQL scripts above
String password = "123456";        // password set for the sa account

String url = "jdbc:sqlserver://" + server + ":" + port
        + ";databaseName=" + databaseName
        + ";encrypt=true;trustServerCertificate=true;";

Connection connection = DriverManager.getConnection(url, "sa", password);
```

> Make sure **TCP/IP** is enabled and the **SQL Server Browser** service is running in
> *SQL Server Configuration Manager*. See the `SQL CONNECTION CHECK/Guide` folder for a full walkthrough.

### 3. Run the Swing app

1. Open the [`SQLServerProject`](SQLServerProject) folder as a project in Apache NetBeans.
2. Add the JDBC driver JAR(s) to the project **Libraries**.
3. Build and run the project — the `SplashScreen` launches into the `LoginPage`, then the `MainDashboard`.

---

## 🗃️ Database / ERD

The schema models advocates, clients, cases, payments, notes, tasks and documents, wired
together with foreign keys (a case references its client, case worker, introducing advocate
and payment). The full entity-relationship diagram:

![Casiac ERD](Images/ERD_CASE.png)

Editable diagram sources live in [`ERD_MAIN/`](ERD_MAIN) (draw.io) and a PDF export is available
in [`Docs/ERD.pdf`](Docs/ERD.pdf).

---

## 📄 License

Licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.
See the [LICENSE](LICENSE) file for details.

© 2026 Parvez Ahammed
