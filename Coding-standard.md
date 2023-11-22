# Coding Standards for Our Project
For the most part, we follow the Python PEP8 convention, which is what our team is familiar with.
However, we've also included some specific guidelines that our team found helpful for code readability and maintainability.

## Code Layout
### Indentation
We use 4 spaces per indentation level for more readability, especially in HTML files. 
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

### Example
```py
def create_friend_status(sender: User, receiver: User, request_status: str = 'Pending') -> FriendStatus:
    """
    Create a friend status record in the database.

    Args:
        sender (User): The User who initiated the friendship request.
        receiver (User): The User who received the friendship request.
        request_status (str, optional): The request status, which can be one of 'Pending',
            'Accepted', or 'Declined'. Defaults to 'Pending' if not specified or if an invalid
            status is provided.

    Returns:
        FriendStatus: The created FriendStatus object representing the friendship request.

    Note:
        - The created FriendStatus object will have an 'is_friend' field set to True if the
          request_status is 'Accepted', indicating that the users are now friends.
    """
    if request_status.title() not in ['Pending', 'Accepted', 'Declined']:
        request_status = 'Pending'

    is_accepted = request_status == 'Accepted'

    friend_status = FriendStatus.objects.create(
        sender=sender,
        receiver=receiver,
        request_status=request_status,
        is_friend=is_accepted
    )

    return friend_status
```

## Style Checker Tools
- flake8

## Testing Tools
- unit test
- coverage 

## Debugger
- Django debug toolbar





