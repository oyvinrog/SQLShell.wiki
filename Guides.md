This page contains short, task-focused guides that demonstrate how to use SQLShell effectively for exploring and querying tabular data.  
Each guide is centered around a concrete workflow and includes short demo videos where relevant.

## Table of Contents

- [Basic Functionality](#basic-functionality)
  - [Drag and Drop Files](#drag-and-drop-files)
- [Explore](#explore)
  - [Explore column distributions](#explore-column-distributions)
  - [Identify candidate keys and functional dependencies](#identify-candidate-keys-and-functional-dependencies)
  - [Analyze column importance](#analyze-column-importance)
  - [Discover classification rules](#discover-classification-rules)
- [Generate Code](#generate-code)
- [Compare Data](#compare-data)


## Basic Functionality

## Drag and Drop Files

SQLShell supports dragging files directly into the interface to load them as tables.

This guide demonstrates how to:
- Drag a CSV file into SQLShell
- Automatically create a table from the file
- Start querying the data immediately

Example: Find salary for all software engineers. Drag the Excel sheet, and type CTRL+F to find "Software engineer".

[Screencast from 2025-12-06 11-36-38.webm](https://github.com/user-attachments/assets/eb5c665c-ee25-4444-914d-b8a5dfbbe726)


**Try it yourself**
1. Drag a CSV file into SQLShell.
2. Confirm the detected table name.
3. Run a simple query:
   ```sql
   SELECT * FROM table_name LIMIT 10;

## Explore

### Explore column distributions

Understanding how values are distributed in a column is often the first step in data exploration.

This guide shows how to:

- Inspect value frequencies
- Identify outliers or dominant categories
- Quickly assess data quality

[column_distribution.webm](https://github.com/user-attachments/assets/6b02d3f3-cda3-4bee-9a74-7cffa268a533)

Typical use cases

- Checking categorical imbalance
- Finding unexpected values
- Spotting data entry issues

### Identify candidate keys and functional dependencies

[identify_candidate_keys_and_functional_dependencies.webm](https://github.com/user-attachments/assets/c7b166cc-ba15-4f84-bbd4-f225dc107c14)


### Analyze column importance

[analyze_importance.webm](https://github.com/user-attachments/assets/84998b61-0bae-4c66-9ac5-8e21a7818b55)


### Discover classification rules

Discover simple classification rules like ('if weather is rainy, then stock goes down').

[discover_classification_rules.webm](https://github.com/user-attachments/assets/c6d64eb3-1427-4bdb-943e-1b27a38a1a3e)

## Generate Code

Join multiple tables automatically. In the current version, we assume you follow certain naming conventions like using `{name}_id`. I.e. you can easily join customer to customer_group if customer_group_id is in both tables.

[join_multiple_tables.webm](https://github.com/user-attachments/assets/83fda793-8ef3-44cf-b0b2-08b40feedb01)

## Compare Data

Compare two datasets to find exact differences (i.e. compare dataset from test with production)

[compare_data.webm](https://github.com/user-attachments/assets/ce4adb9f-dd84-4723-a1fb-8b71e8dab213)

