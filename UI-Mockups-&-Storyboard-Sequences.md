# Table of Contents
* [UI Tool](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#ui-tool)
* [Storyboard Sequences](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#storyboard-sequences)
* [Links of User Stories to UI Page](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#links-of-user-stories-to-related-ui-page)
* List of UI Pages
   * [LoginActivity](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#loginactivity)
   * [CreateAcountActivity](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#createaccountactivity)
   * [YourLibrary](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#yourlibrary)
   * [BorrowedBook](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#borrowedbook)
   * [Add/Edit Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#addedit-book)
   * [ViewBook](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#viewbook)
   * [Delete Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#delete-book)
   * [Requesting List](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestinglist)
   * [Profile](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#profile)
   * [Notification](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#notification)
   * [AvailableBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#availablebookslist)
   * [RequestedBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestedbookslist)
   * [AcceptedBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#acceptedbookslist)

## UI Tool
we will use [figma](https://www.figma.com) for UI Mockups and sequences.

*** 
## Storyboard Sequences
This diagram is subject to change as UI mockups evolve. <br>
If the diagram is not visible or blurry, [Check here](https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/StoryboardSequences.png) for the .png file of the diagram
![Storyboard Sequences Diagram](https://raw.githubusercontent.com/CMPUT301F20T21/Book_Friends/master/doc/UI%20Mockups/StoryboardSequences.png)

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
## Book Options for owner
This is a popup that have two options 
   * Delete the Book
   * View all requests for this book
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20Option.png">
</p>

***
## BorrowedBook
This page will display a list of books that the user borrowed, user can view this page by clicking "Borrow Books" tab under YourLibrary
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrowed%20Books.png">
</p>

***
## Add/Edit Book
This is the page for the **owner** that will display the book details for a specific book, this page include different functionalities:
   * Add a book (all the fields are empty and user have to fill it in OR scan the book to have the details autofilled)
   * Edit a book (all the fields are filled in with the books information), **available** status only
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/AddBook.png">
</p>

***
## ViewBook
This is the page for the **owner** that will display the book details for a specific book, along with few different functionalities:
* RequestedBook:
   * View All requests
* AcceptedBook:
   * Scan to handover
   * View borrower information
* BorrowedBook:
   * Scan to receive a borrowed book
   * View borrower information
<p align="center">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/ViewRequestedBook.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/ViewAcceptedBook.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/ViewBorrowedBook.png">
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
There will be no UI for notifications, instead a push notification that will appear on the android phone, user can click on the notification to direct them to the specific page
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Notification%20Accepted.png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Notification%20Request.png">
</p>

***
## AvailableBooksList
This page will display the list of available books for the **borrower** and the user can search the available books by keywords. 
Click on the book will bring to the page that showing more detailed information(status,owner name,description), and the user can send a request to borrow the book
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrower%20Screen%20(Available).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20details%20(Available).png">
</p>

***
## RequestedBooksList
This page will display the list of requested books for the **borrower**. Click on the book will bring to the page that showing more detailed information(status,owner name,description)
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrower%20Screen%20(Requested).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20details%20(Requested).png">
</p>

***
## AcceptedBooksList
This page will display the list of accepted books for the **borrower**. Click on the book will bring to the page that showing more detailed information(status,owner name,description, meet location, scan to confirm borrowed)
<p align="center">
  <img width="205" height="410" 
src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Borrower%20Screen%20(Accepted).png">
  <img width="205" height="410" src="https://github.com/CMPUT301F20T21/Book_Friends/blob/master/doc/UI%20Mockups/Book%20details%20(Accepted).png">
</p>

***
## Links of User Stories to Related UI Page

### US 01.01.01: [Add/Edit Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#addedit-book)
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).

### US 01.02.01: [Add/Edit Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#addedit-book)
As an owner, I want the book description by scanning it off the book (at least the ISBN).

### US 01.03.01: [YourLibrary](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#yourlibrary)
As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.

### US 01.04.01: [YourLibrary](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#yourlibrary)
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.

### US 01.05.01: [YourLibrary](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#yourlibrary)
As an owner, I want to view a list of all my books, filtered by status.

### US 01.06.01: [Add/Edit Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#addedit-book)
As an owner, I want to view and edit a book description in my books.

### US 01.07.01: [Delete Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#delete-book)
As an owner, I want to delete a book in my books.

### US 02.01.01: [Profile](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#profile)
As an owner or borrower, I want a profile with a unique username and my contact information.

### US 02.02.01: [Profile](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#profile)
As an owner or borrower, I want to edit the contact information in my profile.

### US 02.03.01: [Profile](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#profile)
As an owner or borrower, I want to retrieve and show the profile of a presented username.

### US 03.01.01: [AvailableBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#availablebookslist)
As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.

### US 03.02.01: [AvailableBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#availablebookslist)
As a borrower, I want search results to show each book with its description, owner username, and status.

### US 04.01.01: [AvailableBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#availablebookslist)
As a borrower, I want to request a book that is not currently accepted or borrowed.

### US 04.02.01: [RequestedBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestedbookslist)
As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.

### US 04.03.01: [Notification](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#notification)
As an owner, I want to be notified of a request.

### US 04.04.01: [RequestingList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestinglist)
As an owner, I want to view all the requests on one of my books.

### US 05.01.01: [RequestingList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestinglist)
As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)

### US 05.02.01: [RequestingList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestinglist)
As an owner, I want to decline a request on one of my books.

### US 05.03.01: [Notification](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#notification)
As a borrower, I want to be notified of an accepted request.

### US 05.04.01: [AcceptedBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#acceptedbookslist)
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.

### US 06.01.01: [ViewBook](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#viewbook)
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.

### US 06.02.01: [AcceptedBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#acceptedbookslist)
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.

### US 06.03.01: [BorrowedBook](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#borrowedbook)
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 

### US 07.01.01: [BorrowedBook](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#borrowedbook)
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.

### US 07.02.01: [ViewBook](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#viewbook)
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.

### US 08.01.01: [Add/Edit Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#addedit-book)
As an owner, I want to optionally attach a photograph to a book of mine.

### US 08.02.01: [Add/Edit Book](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#addedit-book)
As an owner, I want to delete any attached photograph for a book of mine.

### US 08.03.01: [YourLibrary](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#yourlibrary) and [AvailableBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#availablebookslist)
As an owner or borrower, I want to view any attached photograph for a book.

### US 09.01.01: [RequestingList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#requestinglist)
As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.

### US 09.02.01: [AcceptedBooksList](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#acceptedbookslist)
As a borrower, I want to view the geo location of where to receive a book I will be borrowing.

[Back to Top](https://github.com/CMPUT301F20T21/Book_Friends/wiki/UI-Mockups-&-Storyboard-Sequences#table-of-contents)