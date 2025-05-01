# 3. Building Block View

## 3.1 Overview

- `Transaction`: Represents a single financial record.
- `TransactionManager`: Manages lists of transactions.
- `PersistenceManager`: Handles saving and loading JSON files.

## 3.2 Relationships

The following section describes how the internal building blocks of the system interact with each other.  
It focuses on the responsibilities and communication between components such as input handling, transaction creation, and data persistence.

Each relationship reflects a logical connection based on usage or data flow, rather than technical implementation details like method calls or class hierarchies.

The goal is to provide a clear understanding of how the major components of BudgetBook cooperate to fulfill the system's functionality.

- **Transaction**
  - Represents a single financial entry and contains the attributes: `Date`, `Description`, `Type`, and `Amount`.

- **TransactionManager**
  - Receives commands from the CLI component.
  - Creates and manages a list of `Transaction` objects based on user input.
  - Passes the transaction list to the `PersistenceManager` for storage.

- **PersistenceManager**
  - Serializes the transaction list and stores it in a JSON file on disk.


## 3.3 Building Block Diagram
![Bausteinansicht](https://github.com/user-attachments/assets/1b0915e7-81b9-439d-b7e4-8306e0baf6a3)