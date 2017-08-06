## Summary
* This activity displays the transaction set data and persons data.
* We can navigate to load transaction sets page, transaction edit page, person summary page, transaction set summary page.

## Workflow
* First check if the current transaction set id is not null. If null, open the transaction sets list activity.
* Fetch the current Transaction set cursor by the available current transaction set id. If cursor is of length 0, open the transaction sets list activity. Else get the name of the loaded Transaction set name into the activity instance variable.
* On activity load, initialize the persons and transactions loaders and attach them to the list views.
* For Person list, the query can be the person data accompanied by the the transaction set contribution, consumption information.
* For Transaction list, the query can be the transaction details, contribution sum.