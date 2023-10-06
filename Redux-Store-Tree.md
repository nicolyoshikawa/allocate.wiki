Allocate uses the following Redux Store:

## session
- set user
  - Sets the logged in user
- remove user
  - Removes the logged in user

## expenses
- reset expenses
  - Resets expense store
- load expenses
  - Gets a list of all expenses
- load expenses by id
  - Gets a list of expenses by id
- create an expense
  - Adds a new expense to the list of expenses
- update an expense
  - Update an expense that the current user owns
- delete an expense
  - Delete an expense that the current user owns

## friends
- user friends
  - Gets a list of friends of the current user

## comments
- load comments
  - Gets a list of all comments for an expense
- load comment by id
  - Gets a comment by id
- create a comment
  - Adds a comment to an expense
- update a comment
  - Update a comment that the current user owns
- delete a comment
  - Delete a comment that the current user owns

## groups
- reset groups
  - Resets groups store
- load groups
  - Gets a list of all groups
- create a group
  - Adds a new group 
