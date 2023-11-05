# Coding Standards for Our Project
For the most part, we follow the Python PEP8 convention along with, which is what our team is familiar with.
However, we've also included some specific guidelines that our team found helpful for code readability and maintainability.

## Code Layout
### Indentation
We use 4 spaces per indentation level for more readable, especially in HTML files. 
### Class Length
Keep classes short, no more than 100 lines per class

## Condition style 
### Comparison
We use `is not` operator rather than `not ... is`. While both expressions are functionally identical, the former is more readable and preferred
### Ternary Operator
Avoid using if-else on a single line.
### Guard Clause

## Naming Convention 
| Type               | Convention                 | Example                |
|--------------------|----------------------------|-----------------------------|
| Modules            | lowercase_with_underscores | `activity_status_utils.py`, `edit_view.py` |
| Classes            | CamelCase                  | `ActivityStatus`, `ActivityFilterer` |
| Variables/Functions| lowercase_with_underscores | `configure_database_settings`, `local_database` | 

### Avoid Nested If-Else
 
## Docstring Style and Type Hints

## Style Checker Tools
- flake8
- coverage 





