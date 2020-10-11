# This page will keep track of our team meeting notes throughout the project
### Monday Oct 12, 2020
During the meeting:
1. Go over the current UI and UML, discuss if anything is missing and/or need to be changed 
2. Start storyboard if not already started, each UI page needs:
    * a description on the functionality
    * what action can bring the user to this page? (clicking which button? under what condition?)  

### Friday Oct 9, 2020
During the meeting:
1. Go over the current UI and UML, discuss if anything is missing and/or need to be changed 

Notes:
   * Change 'Owner' Nav to 'Your Library', having 'Your Books' and 'Borrowed Books' tabs
   * UML: choose a wrapper logic(currently NotificationManager, could be something else) bases on [firebase notification SDK](https://firebase.google.com/products/cloud-messaging)

Questions to ask customer:
   * Scanning the book - do both the owner and borrowers have to scan the book for the status to change to "borrowed"?
   * Does a book allows to have multiple copies(with the same ISBN)?
   * How does borrower return a book? Does the borrower also specify a geo location for both the owner and borrowers to meet?
   * Does firebase notification suffice for the notify user story? what kind of notification?

Task for next few days:
   * Continue to work on Mock UI and UML
   * ask questions above
   * Discuss about the necessity of using IDs for Request and Book and User (vs. querying based on unique fields only)

### Wednesday Oct 7, 2020
During the meeting:
1. Go over the constructed important classes and activities with the team to determine if any part needs revision 
   * This is just some ideas, and not the final decision/implementation

2. Assign each team member to either work on the UI Mockup(using Figma) or UML(using Lucidchart)
   * Mockup UI - Ze, Lucas, Qi
   * UML - Meilin, Khang, Trung

Task for next few days:
   * Mockup UI - Construct the login and main screen page, include navigation and top tabs
   * UML - Construct the entity classes and common activities, don't worry about relationship as for now
        * prioritize more on entity classes

### Monday Oct 5, 2020
During the meeting:

1. Go over the product backlog with the team to determine if any part needs revision 
Task for next few days:

Construct key classes and activities based on product backlog and user stories
* Each member should come up with classes and activities on the user stories you did in the product backlog
* See the meeting notes for below for your responsible section

### Friday Oct 2, 2020
During the meeting:

1. First Meeting, assign tasks for everyone to start the Product Backlog with some User Stories 

Task for next few days:
* Lucas - Books section
* Khang - User Profile and Searching section
* Trung - Borrowing and Return section
* Ze - Photograph and Location section
* Meilin - Requesting section
* Qi - Accepting section