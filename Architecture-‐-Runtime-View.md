# 4. Runtime View

## 4.1 Typical Scenarios
### Example: Adding an Income
1. User selects "Add Income" in the menu.
2. Application prompts for amount and description.
3. New `Transaction` object is created.
4. `TransactionManager` stores the transaction.
5. `PersistenceManager` immediately saves the list to a JSON file.
![Flowchart_add_Transaction](https://github.com/user-attachments/assets/1f14d897-d149-461f-8c3c-cbc7501689fc)

### Example: Viewing Today's Report
1. User selects "View today's report."
2. Application filters transactions by today's date.
3. Results are displayed in tabular form.

