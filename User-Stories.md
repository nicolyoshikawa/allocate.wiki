Allocate has the following user stories:
## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page displaying login, sign up, etc.
      * So that I can easily log out to keep my information secure.

## Friending

### Add Friends
* As a logged in user, I want to be able to add a friend.
  * When I'm on the `/home' page:
    * I can add a friend by entering their email address into the form.
      * So that I can split expenses with friends.

### Viewing Friends
* As a logged in user, I want to be able to view a list of who my friends are.
  * When I'm on the `/friends` page:
    * I can view the a list of the users I am friends with.
      * So that I can read and interact with my friend list.
* As a logged in user, I want to be able to view a selection of the most recent expenses made by my friends.
  * When I'm on the `/friends/:id` page:
    * I can view my balances and expenses between my friends and I.
      * So that I can read and interact with the expenses between my friend and I.

### Updating Friends
* As a logged in user, I want to be able to edit my friend list.
  * When I'm on the `/friends/:id` page:
    * I can see a list of pending friend requests and accept or reject the request.

### Deleting Friends
* As a logged in user, I want to be able to delete a friend.
  * When I'm on the `/friends/:id` page:
    * I can click "Unfriend" to permanently delete a friend.
      * So that when I no longer want to see the balances/expenses between a friend and I, I can easily remove it.
    * I can click "Remove Request" to permanently remove a sent friend request.
      * So that when I no longer want to request to be friends, I can easily remove the request.

## Expenses

### Create an Expense
* As a logged in user, I want to be able to add an expense.
  * When I'm on the `/home` page:
    * I can fill out the new expense form and add a new expense.
      * So that I can split the expense with a friend.
  * When I'm on the `/friends/:id` page:
    * I can fill out the new expense form and add a new expense.
      * So that I can split the expense with a friend.
  * When I enter invalid data on the new expense form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Viewing Expenses
* As a logged in user, I want to be able to view the most recent expenses split with me.
  * When I'm on the `/expenses` page:
    * I can view recently posted expenses.
      * So that I can read and interact with expenses split with me.
* As a logged in user, I want to be able to view a specific expense and the details of it.
  * When I'm on the `/expenses/:id` page:
    * I can view the content of the expense.
      * So that I can read and interact with expenses split with me.

### Updating Expenses
* As a logged in user, I want to be able to edit my expenses by clicking an Edit button associated with the expense.
  * When I'm on the `/expenses/:id` page:
    * I can click "Edit" to make permanent changes to expense I have created.
      * So that I can fix any errors or make updates to my expenses.
  * When I enter invalid data on the expense form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Deleting an Expense
* As a logged in user, I want to be able to delete my expenses by clicking a Delete button associated with the expense.
  * When I'm on the `/expenses/:id` page:
    * I can click "Delete" to permanently delete a expense I have created.
      * So that when I no longer want to split an expense, I can easily remove it.

## Comments

### Creating Comments
* As a logged in user, I want to be able to add a comment for an expense.
  * When I'm on the `/expenses/:id` page:
    * I can fill out the new comment form and add a new comment.
      * So that I can share the comment with the friend splitting the expense.
  * When I enter invalid data on the comment form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Viewing Comments
* As a logged in user, I want to be able to view comments for a specific expense.
  * When I'm on the `/expenses/:id` page:
    * I can view the content of the expense, as well as the posted comments.
      * So that I can read and interact with comments of others.

### Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the expense anywhere that expense appears.
  * When I'm on the `/expenses/:id` page:
    * I can click "Edit" to make permanent changes to comments I have posted.
      * So that I can fix any errors or make updates to my comments.
  * When I enter invalid data on the comments form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Deleting Comments
* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the expense anywhere that expense appears.
  * When I'm on the `/expenses/:id` page:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I no longer want to share a comment, I can easily remove it.