This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Authentication
* Users can sign up.
  * `POST /api/auth/signup`
* Users can log in.
  * `POST /api/auth/login`
* Users can log out.
  * `POST /api/auth/logout`

## Friending
* A logged in user can view the friends they have and pending requests. 
  * `GET /api/users/friends`
* A logged in user can add a friend.
  * `POST /api/friend/request/<targetEmail>`
* A logged in user can accept a friend request.
  * `PUT /api/friend/accept/<int:targetId>`
* A logged in user can unfriend a friend.
  * `DELETE /api/friend/remove/<int:targetId>`

## Expenses 
* A logged in user can view all expenses.
  * `GET /api/expenses`
* A logged in user can view a specific expense.
  * `GET /api/expenses/<int:id>`
* A logged in user can add an expense.
  * `POST /api/expenses`
* A logged in user can update an expense if they created it.
  * `PUT /api/expenses/<int:id>`
* A logged in user can delete an expense if they created it.
  * `DELETE /api/expenses/<int:id>`

## Comments 
* A logged in user can read comments.
  * `GET /api/comments`
* A logged in user can read a comment for an expense.
  * `GET /api/comments/<int:id>`
* A logged in user can read all comments for an expense.
  * `GET /api/expenses/<int:id>/comments`
* A logged in user can create a comment for an expense.
  * `POST /api/expenses/<int:id>/comments`
* A logged in user can update their comment for an expense.
  * `PUT /api/comments/<int:id>`
* A logged in user can delete their comment for an expense.
  * `DELETE /api/comments/<int:id>`

## Comments 
* A logged in user can read comments.
  * `GET /api/comments`
* A logged in user can read a comment for an expense.
  * `GET /api/comments/<int:id>`
* A logged in user can read all comments for an expense.
  * `GET /api/expenses/<int:id>/comments`
* A logged in user can create a comment for an expense.
  * `POST /api/expenses/<int:id>/comments`
* A logged in user can update their comment for an expense.
  * `PUT /api/comments/<int:id>`
* A logged in user can delete their comment for an expense.
  * `DELETE /api/comments/<int:id>`

***
