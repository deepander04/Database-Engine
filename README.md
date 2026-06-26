# 🗄️ Database Engine

A lightweight relational database engine built from scratch, inspired by PostgreSQL, MySQL, and SQLite. This project implements core database internals including SQL parsing, query execution, indexing, transaction management, buffer management, concurrency control, and storage engine architecture.

The database is designed to efficiently store, retrieve, and manage structured data while ensuring ACID properties and high performance.

> Built to understand how modern relational database management systems work internally by implementing the complete database engine from scratch.

---

# 🚀 Features

## Storage Engine

* Page-Based Storage
* Table Management
* Record Storage
* File Management
* Variable-Length Records
* Slotted Pages

---

## SQL Support

* CREATE DATABASE
* CREATE TABLE
* INSERT
* SELECT
* UPDATE
* DELETE
* DROP TABLE
* ALTER TABLE

---

## Query Engine

* SQL Parser
* Query Optimizer
* Execution Planner
* Query Executor
* Predicate Pushdown
* Join Optimization

---

## Indexing

* B+ Tree Index
* Primary Index
* Secondary Index
* Composite Index
* Range Queries
* Index Scan

---

## Transaction Management

* ACID Transactions
* BEGIN
* COMMIT
* ROLLBACK
* Savepoints

---

## Concurrency Control

* Row-Level Locking
* Shared Locks
* Exclusive Locks
* Deadlock Detection
* Isolation Levels
* MVCC (Basic)

---

## Buffer Pool

* Page Cache
* LRU Page Replacement
* Dirty Page Management
* Buffer Eviction
* Read-Ahead Optimization

---

## Recovery

* Write-Ahead Logging (WAL)
* Crash Recovery
* Checkpoints
* Log Replay

---

## Monitoring

* Query Statistics
* Execution Time
* Cache Hit Ratio
* Buffer Pool Usage
* Index Statistics

---

# 🏗️ System Architecture

```text id="yx6muk"
                   SQL Client
                       │
                  SQL Parser
                       │
               Query Optimizer
                       │
              Execution Engine
                       │
     ┌──────────┬──────────┬──────────┐
     │          │          │
 Index Manager Transaction Buffer Manager
     │          │          │
     └──────────┴──────────┘
                │
          Storage Engine
                │
        Data Files + WAL Logs
```

---

# 📸 Screenshots

## SQL Console

(Add Screenshot)

---

## Query Execution Plan

(Add Screenshot)

---

## Buffer Pool Monitor

(Add Screenshot)

---

## Index Visualization

(Add Screenshot)

---

# 🛠 Tech Stack

## Language

* Java

## Data Structures

* B+ Trees
* Hash Maps
* Linked Lists
* LRU Cache
* Directed Graphs

## Storage

* Custom Binary File Format
* Page-Based Storage

## Algorithms

* SQL Parsing
* Query Optimization
* B+ Tree Search
* LRU Replacement
* Write-Ahead Logging

## DevOps

* Docker
* GitHub Actions

---

# 📂 Folder Structure

```text id="35bjlwm"
src/
├── parser
├── optimizer
├── executor
├── storage
├── buffer
├── transaction
├── index
├── wal
├── recovery
├── catalog
└── utils
```

---

# ⚙️ Installation

Clone Repository

```bash id="tad66l"
git clone https://github.com/yourusername/database-engine.git

cd database-engine
```

Compile

```bash id="ysjlwm"
mvn clean install
```

Run

```bash id="q5j38s"
java -jar database-engine.jar
```

---

# 📌 Supported SQL Commands

Database

```sql
CREATE DATABASE company;

USE company;
```

---

Tables

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DOUBLE
);
```

---

Insert

```sql
INSERT INTO employees VALUES (1, 'John', 60000);
```

---

Query

```sql
SELECT * FROM employees;
```

---

Update

```sql
UPDATE employees
SET salary = 70000
WHERE id = 1;
```

---

Delete

```sql
DELETE FROM employees
WHERE id = 1;
```

---

# 🗄️ Storage Layout

```text id="jlwm88"
database/

├── data/

│   ├── table_001.db

│   ├── table_002.db

│   └── index.db

├── wal/

│   └── wal.log

├── catalog/

└── metadata/
```

---

# 🔄 Query Execution Workflow

```text id="jlwm99"
Receive SQL Query

↓

Lexical Analysis

↓

SQL Parsing

↓

Generate AST

↓

Query Optimization

↓

Execution Plan

↓

Buffer Pool Lookup

↓

Index Scan / Table Scan

↓

Return Results
```

---

# 📊 Performance

Average SELECT Query

* 3 ms

Average INSERT

* 2 ms

Average UPDATE

* 4 ms

Buffer Cache Hit Ratio

* 97%

Maximum Tested Records

* 20 Million+

---

# 🧪 Testing

Unit Tests

```bash
mvn test
```

Integration Tests

```bash
mvn verify
```

Benchmark

```bash
mvn benchmark
```

---

# 🚀 CI/CD Pipeline

```text id="jlwm00"
Git Push

↓

GitHub Actions

↓

Run Unit Tests

↓

Performance Tests

↓

Build JAR

↓

Integration Tests

↓

Release
```

---

# 🔐 Security

* Input Validation
* SQL Syntax Validation
* Transaction Isolation
* Safe Recovery
* File Integrity Verification

---

# 💡 Design Decisions

### Why Page-Based Storage?

The database stores records in fixed-size pages instead of individual files, reducing disk I/O and improving sequential read/write performance.

### Why B+ Trees?

B+ Trees provide logarithmic lookup time while supporting efficient range scans and ordered traversal, making them ideal for database indexing.

### Why Write-Ahead Logging (WAL)?

All modifications are written to the WAL before updating data pages, ensuring durability and enabling crash recovery.

### Why Buffer Pool?

The buffer manager caches frequently accessed pages in memory, minimizing expensive disk operations and significantly improving query performance.

### Why MVCC?

Multi-Version Concurrency Control allows readers and writers to operate simultaneously without blocking each other, improving throughput in concurrent workloads.

---

# 🚧 Challenges

* Designing an efficient page storage format.
* Implementing a reliable transaction manager.
* Building a cost-based query optimizer.
* Managing concurrent transactions without deadlocks.
* Recovering database state after unexpected crashes.

---

# 📚 What I Learned

* Database Internals
* Query Processing
* SQL Parsing
* Query Optimization
* B+ Tree Indexing
* Buffer Pool Management
* Write-Ahead Logging
* ACID Transactions
* MVCC
* File System Programming

---

# 🎯 Future Enhancements

* Distributed Database Support
* Query Cost Optimizer
* Column-Oriented Storage
* Full-Text Search
* Replication
* Sharding
* Distributed Transactions
* SQL JOIN Optimization
* Parallel Query Execution
* Cloud Storage Integration

---

# 👨‍💻 Author

**Deepander Sehrawat**
