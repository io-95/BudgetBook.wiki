# 2. Context Boundary

## 2.1 External Systems
- **JSON File**: Used for persisting and loading and saving transaction data.
- **Future GUI**: Planned as an additional user interface.
- **Console**: Current interface for user interaction.

## 2.2 Context Diagram
![Kontextabgrenzung](https://github.com/user-attachments/assets/228bc215-e56f-4679-be8e-2aa957653bcb)
Name          | Descriptoine
--------------|--------------
| User        | Person who interacts with the application via the CLI |
| JSON file   | Persistent file used to store transaction data in JSON format |

## 2.3 Interfaces
- Users can specify the folder location using the `-p` parameter when launching BudgetBook.
- The command line interface is intentionally kept simple: the user selects actions by entering a single digit corresponding to the desired command, as shown below:
``` 
[1] Add income, [2] Add expense, [3] Show report, [0] Exit
```
Output will be displayed in a simple table format, for example:
```
Date       | Description       | Type(+/-) Amount |
---------------------------------------------------
2025-04-30 | Coffee            | -            3.50| 
2025-04-30 | Freelance project | +          250.00|
```
- The Descriptions may be up to 200 characters long.