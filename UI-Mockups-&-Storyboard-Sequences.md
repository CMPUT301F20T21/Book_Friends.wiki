## UI Tool
we will use [figma](https://www.figma.com) for UI Mockups and sequences.

*** 
## Storyboard Sequences
This diagram is subject to change as UI mockups evolve.
![Storyboard Sequences Diagram](https://raw.githubusercontent.com/CMPUT301F20T21/Book_Friends/master/doc/UI%20Mockups/StoryboardSequences.png)
***
## Links of User Stories to Related UI Page

***
## LoginActivity
This is the start page for the App if no user is signed in, this page will ask for username and password credentials for user to log in and also provide a button/link for user to create a new account. This will also be the page to display when user logout.
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Login%20Screen.png">
</p>

***
## CreateAccountActivity
This page will be displyed when user clicked the "Create One" text in the LoginActivity above. It will ask user to input username, password, confirm the password, phone number and email address. The username field must be unique for each account.
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Create%20Account.png">
</p>

***
## YourLibrary
Default page after user logged in, this page will display a list of books that the owner added. The books list can be filtered by status.
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Your%20Library.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Filter.png">
</p>

***
## BorrowedBook
This page will display a list of books that the user borrowed, user can view this page by clicking "Borrow Books" tab under YourLibrary
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrowed%20Books.png">
</p>

***
## Add/Edit Book
This is the page that will display the book details for a specific book, this page include different functionalities:
   * Add a book (all the fields are empty and user have to fill it in OR scan the book to have the details autofilled)
   * Edit a book (all the fields are filled in with the books information)
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/AddBook.png">
</p>

***
## Delete Book
This is the page shows the functionality of deleting a book
   * Swipe to delete a book
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Your%20Library%20(Delete%20a%20book).png">
</p>


***
## RequestingList
This page will list all requests for a specific book for owner to view, owner can decline request(s), accept a request(which will decline all other request) and specify a geographic location to meet 
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Request%20List%20of%20A%20Book.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Confirm%20Request.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Set%20Geo%20Location.png">
</p>

***
## Profile
This page will display the user's own profile which contains the contact information. The contact information can be edited. Click the search icon will allow the user to search and view other user's profiles if entering presented usernames
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Profile.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Edit%20Profile.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Search%20Profile.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Other's%20Profile.png">
</p>

***
## Notification
This page will display the notifications when books are accepted(under INCOMING tab) or requested(under REQUESTED tab)
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Notification(Incoming).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Notification(Requested).png">
</p>

***
## AvailableBooksList
This page will display the list of available books and the user can search the available books by keywords. 
Click on the book will bring to the page that showing more detailed information(status,owner name,description), and the user can send a request to borrow the book
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrower%20Screen%20(Available).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20details%20(Available).png">
</p>

***
## RequestedBooksList
This page will display the list of requested books. Click on the book will bring to the page that showing more detailed information(status,owner name,description)
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrower%20Screen%20(Requested).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20details%20(Requested).png">
</p>

***
## AcceptedBooksList
This page will display the list of accepted books. Click on the book will bring to the page that showing more detailed information(status,owner name,description, meet location, scan to confirm borrowed)
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrower%20Screen%20(Accepted).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20details%20(Accepted).png">
</p>