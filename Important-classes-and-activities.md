## Below are a list of important classes and activities to consider when building the mock UI and/or UML class diagrams

### General

1. LoginScreen
* provides user the ability to login, or create a new account
* could have: resetting a user's password based on email

2. MainScreen(MainActivity)
* Have a bottom navigation including at least three components: owner, borrower, and me(where user can view their own information and profile)
  * Resource to consider: https://material.io/components/bottom-navigation

***

### Books (US 01.0X.01)

#### Entities

##### Book (discuss)
* ISBN: the unique isbn code for identifying a book
* title, author, published_at, etc.
> lucas: This is not a physical book, but a publication record. a physical book owned by a user should be another entity for clearer data.

##### OwnedBook (alt name: BookCopy) (discuss)
* ISBN
* status: one of (available, requested, accepted, borrowed)
* owner: User.username
* description: optional text filled by owner
* possibly overwrite/mask the publication's book details?
> lucas: 1. possibly does not have to be stored under User 2. possibly extends Book in Java but not when serializing/backend

#### Activities

##### BookList
* list: Array of OwnedBooks
* show for each item: title, author, description, status, current borrower username, (ISBN?)
* delete
* not necessarily an activity here if we use tabs?

##### BookAddActivity (discuss)
* fields to fill: title, author, ISBN
* scanning from barcode, includes API call to get book details
> BookAdd: lucas: we need to check if the isbn is in database or not. should we upsert anyway or follow database data?

##### BookDetailEditActivity (discuss)
* merge view and edit in same activity?
* delete
> Delete: lucas: what happens next when users delete their owned books? Tickets (cleaning up all tickets to this copy), Books (do we remove the publication or keep it)

*** 

### Photographs (US 08.0X.01)
All functionalities in this  this section of US stories can be incorporated with "add/edit book activity", and "book list activity"

*** 

### Location (US 09.0X.01)

1. MapActivity
* To start this child activity, the parent activity should pass in the following information to the intent:
    * The user entity class that owns the book
    * the Book entity class
* To finish this child activity, the geo location should be saved to the book entity class or to the backend server
* There should also be a "back" or "cancel" button that will cancel this activity

***

### Accepting(US 05.0X.01)
1. Accept/Decline activity
* This activity incorporates with "requesting activity". 
* It has "accept" and "decline" bottom to accept or decline a request.
2. Notification activity
* This activity incorporates with "MainActivity". 
* Go to "borrower" to see the notification. (or add Notification component in MainActivity to see all notifications)
3. View accepted activity
* This activity allows viewing the list of accepted book requests as a borrower.
* Get detailed information from Book entity class with its description and owner username.

***

### Requesting(US 04.0X.01)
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

3. Notification for owner Activity
This function incorporates with Main Activity, to see the notification, user should choose owner component, then go to Notification Activity to see the notification.

4.View request list activity(for owner)
* This activity should allow owner to view the request list
 * below information should be passed:
   * the Book entity class, OR
   * ISBN number (unique)
   * Book name 
   * Book status(different for each user)

***
 
### User Profile (US 02.0X.01)
1. UserProfile activity
* Display unique username
* This activity allow user to view or edit their contact information
* This activity also allow user to view other user information, but no edit permission.
2. User entity class
* username: string (needs to be unique, handled when registering)
* contact information: string

***

### Searching (US 03.0X.01)
1. Searching activity
* This activity will include a search bar where user can input a keyword
* This activity will return a list of books that are not currently accepted or borrowed whose description contains the keyword.
* Search result will be a list item with description, owner username, and status.
2. SearchResult entity class
* owner username: string
* description: string
* status: string

***

### Borrowing (US 06.0X.01)
1. Scanner activity
* This is an essential activity. There should be a button that pop up the camera, which allows user to scan a ISBN code of a book
* Also allows the user to specify the action after scanning a ISBN code (the app should know if the scanned book belongs to the user or not so that it can set him/her as owner or borrower) For this part, the action will result in the status change of the book (set to "borrowed")
2. List of borrowed books activity
* the activity will displays a list of books that have been borrowed by each user (No edit allowed)
3. Entity classes
* The camera with a functionality of scanning ISBN codes should be the main class
* And a class that corresponds to the display of borrowed books.

***

### Returning (US 07.0x.01)
1. Scanner activity
* This scanner activity of returning and borrowing should be the same. The only difference is the action after scanning ISBN codes
* For this, the status of the scanned book should be set to "available"
2. Entity classes
* Same as borrowing