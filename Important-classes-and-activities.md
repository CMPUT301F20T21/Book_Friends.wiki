## Below are a list of important classes and activities to consider when building the mock UI and/or UML class diagrams

### General

1. LoginScreen
* provides user the ability to login, or create a new account
* could have: resetting a user's password based on email

2. MainScreen(MainActivity)
* Have a bottom navigation including at least three components: owner, borrower, and me(where user can view their own information and profile)
  * Resource to consider: https://material.io/components/bottom-navigation

### Photographs (US 08.0X.01)
All functionalities in this  this section of US stories can be incorporated with "add/edit book activity", and "book list activity"

### Location (US 09.0X.01)

1. MapActivity
* To start this child activity, the parent activity should pass in the following information to the intent:
    * the Book entity class, OR
    * ISBN number (unique)
    * Book name (optional)
* To finish this child activity, the geo location should be saved to the book entity class or to the backend server
* There should also be a "back" or "cancel" button that will cancel this activity

### Accepting(US 05.0X.01)
* Function incorporates with "requesting activity". Have "accept" and "decline" bottom to accept or decline a request.
* Function incorporates with "book list activity" to view the details of accepted book requests as a borrower.