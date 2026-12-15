1. Student – Search Books
   
   ##**Acceptance critearia**

    Given the student is logged into the system.

    When the student enters a book title, author name, or ISBN in the search bar.

    Then the system should display the matching books with their details and availability status.

3. Student – Issue a Book
   
   ##**Acceptance critearia**

    Given the student is logged into the system.

    And the selected book is available.

    When the student requests to issue the book.

    Then the system should issue the book successfully and update its availability status.

4. Librarian – Add Books
   
##**Acceptance critearia**

    Given the librarian is logged into the system.

    When the librarian enters valid book details, such as title, author, ISBN, and quantity.

    Then the system should add the book successfully and display a confirmation message.

5. Librarian – Update Book Status
   
##**Acceptance critearia**

    Given the librarian is logged into the system.

    And the selected book exists in the system.

    When the librarian updates the book status (Available or Issued).

    Then the system should update the book status successfully and reflect the changes in the book records.

6. Admin – Manage Users
7. 
##**Acceptance critearia**

    Given the admin is logged into the system.

    When the admin adds, updates, or deletes a user account.

    Then the system should save the changes successfully and update the user records.

8. Admin – Generate Reports
   
##**Acceptance critearia**

    Given the admin is logged into the system.

    When the admin requests a library usage report.

    Then the system should generate and display a report containing issued books, available books, registered users, and overdue books.
