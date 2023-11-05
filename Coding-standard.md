# Coding Standards for Our Project
For the most part, we follow the Python PEP8 convention along with, which is what our team is familiar with.
However, we've also included some specific guidelines that our team found helpful for code readability and maintainability.

## Code Layout
### Indentation
We use 4 spaces per indentation level for more readable, especially in HTML files. 
### Class Length
Keep classes short, no more than 100 lines per class.

## Condition style 
### Comparison
We use `is not` operator rather than `not ... is`. While both expressions are functionally identical, the former is more readable and preferred.
### Ternary Operator
Avoid using if-else on a single line.
### Guard Clause
We use guard clauses to simplify conditional logic. This reduces nesting and helps keep the code cleaner.
### Avoid Nested If-Else
We avoid nesting if-else statements by breaking complex logic into smaller functions.

## Naming Convention 
| Type               | Convention                 | Example                |
|--------------------|----------------------------|-----------------------------|
| Modules            | lowercase_with_underscores | `activity_status_utils.py`, `edit_view.py` |
| Classes            | CamelCase                  | `ActivityStatus`, `ActivityFilterer` |
| Variables/Functions| lowercase_with_underscores | `configure_database_settings`, `local_database` | 

## Docstring Style and Type Hints
### Docstring Requirement
Every public class and function are required to have a docstring that explains its functionality and usage. We use the Google docstring format for consistency and readability.
### Type Hints
We use Python type hinting system for specifying parameter and return values. 

## Style Checker Tools
- flake8
- coverage 





