# Summary
* This activity displays the list of transaction sets
# Workflow
## Setting up loader and transaction set names array
* First check if the current transaction set id is null. If not null, open the Home activity.
* Fetch the transaction sets list cursor and attach it to the list view. The query fetches the transaction sets details, total transaction set contribution, transaction set date range
* Update get the transaction sets names array from cursor queried from content provider in an async task
### Transaction Set List Item Rename Button Listener
### Transaction Set List Item Load Button Listener
### Transaction Set List Item Delete Button Listener
### Create Transaction Set button Listener 
