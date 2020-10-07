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
    * The user entity class that owns the book
    * the Book entity class
* To finish this child activity, the geo location should be saved to the book entity class or to the backend server
* There should also be a "back" or "cancel" button that will cancel this activity

### Accepting(US 05.0X.01)
* Function incorporates with "requesting activity". Have "accept" and "decline" bottom to accept or decline a request.
* Function incorporates with "book list activity" to view the details of accepted book requests as a borrower.
### Requesting(US 05.0X.01)
* Requesting function should incorporates with "Main activity". Have "To request a book" button to request book
* User who tap the "To request a book" will go to Requesting activity
1.Requesting activity
* This activity should allow user to choose available books from book list.
 * To do so, add a button "choose available books", tapping this should lead user to "book list activity"
 * There should be a "check if the book available" function, only books are allowed to borrow will appear in the book list after clicking 
 "choose available books".        (***personal idea for doing this***)
 * Have "OK" "Cancel" button to finish choosing or cancel choosing. Back to "Requesting activity" 
 * Have "SEND" button to send request, "CANCEL" button to cancel request
2.View request status activity
* This activity should allow user to view the details of the requested book
 * below information should be passed:
   * the Book entity class, OR
   * ISBN number (unique)
   * Book name 
   * Book status
3.

 