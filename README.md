# Assignment-2-
 User Stories and Acceptance Criteria
Online Library management system
# Stakeholder
- student
- librarian
- admin
#**User Stories**
## Student
# US-1:
As a student, I want to search books, so that i can find study material easily.
# US-2:
As a  student ,I want to issue a book,so that i can borrow it.
# US-3:
As a student, i want to search for books, so that i can find my required books.
# US-4:
As a student, i want to borrow books, so that i can read them at home.
# US-5:
As a student,i want to return books,so that i can complete the borrowing process.
# US-6:
As a student, i want to check book availability, so that i know whether a book is available.
# US-7:
As a student, i want to view my borrowed books,so that i can track my book records.

## Library
# US-1:
As a Librarian, I want to add books, so that students can access them.
# US-2:
As a Librarian, I want to update book status, so that availability is accurate.
# US-3:
As a librarian, i want to issue books to students ,so that students can borrow books.
# US-4:
As a librarian ,i want to accept returned books, so that book records remain updated.
# US-5:
As a librarian, i want to maintain book records, so that library information stays organized.
# US-6:
As a librarian , i want to calculate late return fines , so that students follow return dates.
# US-7:
As  a librarian , i want to check available books, so that i can help students find books.
## Admin
# US-1:
As an Admin, I  want to manage users, so that access is controlled.
# US-2:
As an Admin, I want  reports, so that usage can be monitored.
# US-3:
As a admin , i want to add new students, so that they can use the library.
# US-4:
As a admin, i want to add new books,so that the library collection increases.
# US-5:
As a admin, i want to delete book records, so that outdated records are removed.
# US-6:
As a admin, i want to manage student accounts , so that library access is controlled.
# US-7:
As a admin, i want to view library reports, so that i can track library activities.
# **Acceptance Criteria **
## Student
# US-1:
Given the students is logged in.
when the student search a book.
then matching books should be display.
# US-2:
Given the students is logged in.
when the student searches a book using its title,author,or ISBN then matching books should be display
# US-3:
Given student is logged into the system.
when student enters a book name in the search box.
then the system should display matching books.
 # US-4:
 Given a book is available in the library.
 when student requests to borrow the book.
 then the system should issue the book and update its availability.
 # US-5:
 Given student has borrowed a book.
 when student returns the book to the librarian.
 then the book status should be updated to available after return processing.
 # US-6:
 Given student is logged into the system.
 when student searches for a particular book.
 then the system should show whether the book is available or not available.
 # US-7:
 Given student is logged into the system.
 when student opens the my books section.
 then the system should display all currently borrowed books and their due dates.
## Admin
# US-1:
Manage  Books
Given the admin is logged in.
when the admin adds a new book.
then the system should save the  book details successfully.
# US-2:
update book details
given the admin is logged in.
when the admin updates a books details.
then the system should save the updated information.
# US-3:
Given admin is logged into the system.
when admin enters student details and clicks add.
then the student should be successfully registered.
# US-4:
Given admin is logged into the system.
when admin enters book details and saves them.
then the book should be added to the database.
# US-5:
Given admin is logged into the system.
when admin selects a book and clicks delete.
then the selected book record should be deleted.
# US-6:
Given admin has access to student accounts.
when admin updates or blocks a student account.
then the account details or access status should be updated.
# US-7:
Given admin is logged into the system.
when admin selects the reports option.
then the system should display library activity reports.
## Librarian
# US-1:
Given a student is registered and the book is available.
when librarian issues the book to the student.
then the system should save the issue details and update book availability.
# US-2:
Given a student has an issued book.
when librarian accepts the returned book.
then the system should updated the return status.
# US-3:
Given librarian is logged into the system.
when librarian adds or updates book information.
then the book records should be updated successfully.
# US-4:
Given a student returns a book after the due date.
when librarian records the return.
then the system should calculate the applicable fine.
# US-5:
Given librarian is logged into the system.
when librarian searches for a book.
then the system should display the book's availability status



