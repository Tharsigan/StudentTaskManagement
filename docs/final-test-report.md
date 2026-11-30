Final Test Report

Library Management System

Course: CSE2552 – Software Configuration Management
University: University of Sri Jayewardenepura
Faculty: Faculty of Computing
Project: Library Management System
Version: 1.0.0
Baseline ID: BL-02
Testing Type: Final System Testing
Date: 30 November 2026

⸻

1. Introduction

This document records the final testing activities performed on the Library Management System after integrating the approved change requests.

The purpose of final testing is to verify that all existing functionalities work correctly and that the newly implemented CR-04 feature does not negatively affect existing functionality.

2. Testing Scope

The following functionalities were included in the final testing:

1. Add books.
2. View the book collection.
3. Borrow books.
4. Return borrowed books.
5. Remove books.
6. Search books by title.
7. Search books by author.
8. Validate book input fields.
9. Update book statistics.
10. Filter books by availability.
11. Verify CR-04 functionality.
12. Verify existing features after integration.

3. Test Environment

Item	Description
Operating System	macOS
Browser	Google Chrome
Frontend	HTML5, CSS3, JavaScript
Version Control	Git
Repository Hosting	GitHub
Branch	main
Final Version	v1.0.0

4. Final Test Results

Test ID	Test Description	Expected Result	Actual Result	Status
TC01	Add a book	Book is added successfully	Book added successfully	PASS
TC02	Empty book title	Validation prevents submission	Empty title rejected	PASS
TC03	Empty author	Validation prevents submission	Empty author rejected	PASS
TC04	Borrow a book	Status changes to Borrowed	Status updated successfully	PASS
TC05	Return a book	Status changes to Available	Book returned successfully	PASS
TC06	Remove a book	Selected book is removed	Book removed successfully	PASS
TC07	Search by title	Matching books are displayed	Matching books displayed	PASS
TC08	Search by author	Matching books are displayed	Matching books displayed	PASS
TC09	Search without matches	No matching books message appears	No matching books message displayed	PASS
TC10	Update statistics	Book counts update correctly	Statistics updated correctly	PASS
TC11	CR-04 feature	New functionality works correctly	Feature worked as expected	PASS
TC12	Existing features	Existing functionality remains unaffected	All existing features worked correctly	PASS

5. CR-04 Feature Testing

The newly implemented CR-04 functionality was tested successfully.

The following aspects were verified:

* New functionality works as expected.
* Input validation works correctly.
* User interface displays the expected results.
* Existing functionality is not affected.
* No unexpected errors occurred.

CR-04 Test Result: PASS

6. Regression Testing

Regression testing was performed to ensure that integrating CR-04 did not affect previously implemented functionalities.

The following features were retested successfully:

* Adding books.
* Borrowing and returning books.
* Removing books.
* Searching books.
* Updating statistics.
* Input validation.

Regression Testing Result: PASS

7. Overall Testing Summary

Result	Count
Total Test Cases	12
Passed	12
Failed	0
Not Run	0
Success Rate	100%

8. Conclusion

The final testing process confirmed that all 12 test cases passed successfully.

The existing functionalities continued to operate correctly after integrating CR-04. The newly implemented functionality also worked as expected.

No failures were identified during final testing. Therefore, the Library Management System is considered stable and ready for the final SCM baseline.

⸻

Final Testing Status: PASSED
Final Baseline: v1.0.0
Baseline ID: BL-02