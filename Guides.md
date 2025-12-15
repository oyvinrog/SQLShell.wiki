# SQLShell Guides

This page contains short, task-focused guides that demonstrate how to use SQLShell for exploring and querying tabular data.  
Each guide focuses on a specific capability and is accompanied by a short demo video.

## Table of Contents

- [[Basic Functionality](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#basic-functionality)](#basic-functionality)
  - [[Drag and Drop Files](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#drag-and-drop-files)](#drag-and-drop-files)
- [[Explore](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#explore)](#explore)
  - [[Explore column distributions](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#explore-column-distributions)](#explore-column-distributions)
  - [[Identify candidate keys and functional dependencies](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#identify-candidate-keys-and-functional-dependencies)](#identify-candidate-keys-and-functional-dependencies)
  - [[Analyze column importance](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#analyze-column-importance)](#analyze-column-importance)
  - [[Discover classification rules](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#discover-classification-rules)](#discover-classification-rules)
- [[Generate Code](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#generate-code)](#generate-code)
- [[Compare Data](https://github.com/oyvinrog/SQLShell/wiki/Guides/_edit#compare-data)](#compare-data)

## Basic Functionality

### Drag and Drop Files

SQLShell allows you to drag files directly into the interface and load them as tables.

This guide demonstrates how to:

- Drag a file into SQLShell
- Automatically create a table from the file
- Begin interacting with the data immediately

**Example**  
To find salaries for software engineers, drag an Excel file into SQLShell and press CTRL+F to search for "Software engineer".

[[Screencast from 2025-12-06 11-36-38.webm](https://github.com/user-attachments/assets/eb5c665c-ee25-4444-914d-b8a5dfbbe726)](https://github.com/user-attachments/assets/eb5c665c-ee25-4444-914d-b8a5dfbbe726)

**Try it yourself**

1. Drag a CSV or Excel file into SQLShell.

2. Confirm the detected table name.

3. Run a simple query:

   SELECT * FROM table_name LIMIT 10;

## Explore

### Explore column distributions

Inspecting how values are distributed within a column is often an initial step when exploring unfamiliar data.

This guide demonstrates how to:

- View value frequencies
- Identify dominant values or outliers
- Get a quick overview of column contents

[[column_distribution.webm](https://github.com/user-attachments/assets/6b02d3f3-cda3-4bee-9a74-7cffa268a533)](https://github.com/user-attachments/assets/6b02d3f3-cda3-4bee-9a74-7cffa268a533)

**Typical use cases**

- Checking for categorical imbalance
- Detecting unexpected or rare values
- Identifying potential data quality issues

### Identify candidate keys and functional dependencies

This guide demonstrates how SQLShell can be used to analyze tables in order to identify candidate keys and functional dependencies.

[[identify_candidate_keys_and_functional_dependencies.webm](https://github.com/user-attachments/assets/c7b166cc-ba15-4f84-bbd4-f225dc107c14)](https://github.com/user-attachments/assets/c7b166cc-ba15-4f84-bbd4-f225dc107c14)

### Analyze column importance

This guide shows how to assess the relative importance of columns with respect to a target variable.

[[analyze_importance.webm](https://github.com/user-attachments/assets/84998b61-0bae-4c66-9ac5-8e21a7818b55)](https://github.com/user-attachments/assets/84998b61-0bae-4c66-9ac5-8e21a7818b55)

### Discover classification rules

SQLShell can be used to discover simple, human-readable classification rules.

**Example**  
If weather is rainy, then stock goes down.

[[discover_classification_rules.webm](https://github.com/user-attachments/assets/c6d64eb3-1427-4bdb-943e-1b27a38a1a3e)](https://github.com/user-attachments/assets/c6d64eb3-1427-4bdb-943e-1b27a38a1a3e)

## Generate Code

This guide demonstrates automatic generation of join code for multiple tables.

In the current version, SQLShell assumes certain naming conventions, such as the use of {name}_id.  
For example, customer can be joined to customer_group if customer_group_id exists in both tables.

[[join_multiple_tables.webm](https://github.com/user-attachments/assets/83fda793-8ef3-44cf-b0b2-08b40feedb01)](https://github.com/user-attachments/assets/83fda793-8ef3-44cf-b0b2-08b40feedb01)

## Compare Data

This guide demonstrates how to compare two datasets to find exact differences.

A typical use case is comparing data from a test environment with production data.

[[compare_data.webm](https://github.com/user-attachments/assets/ce4adb9f-dd84-4723-a1fb-8b71e8dab213)](https://github.com/user-attachments/assets/ce4adb9f-dd84-4723-a1fb-8b71e8dab213)