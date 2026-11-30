Software Configuration Management Record

StudentTaskManagement – Library Management System

Course: CSE2552 – Software Configuration Management
University: University of Sri Jayewardenepura
Faculty: Faculty of Computing
Degree: Bachelor of Computing Honours in Software Engineering

⸻

1. Project Information

Item	Description
Project Name	StudentTaskManagement – Library Management System
Project Type	Web Application
Technologies	HTML, CSS, JavaScript
Initial Version	v0.1.0
Final Version	v1.0.0
Purpose	To document and manage configuration items, change requests, version history and baselines of the project.

2. Configuration Items

The following configuration items are maintained throughout the project.

CI ID	Configuration Item	Type	Owner	Version/Status
CI-01	index.html	Source Code	Developer	v1.0.0
CI-02	style.css	Source Code	Developer	v1.0.0
CI-03	script.js	Source Code	Developer	v1.0.0
CI-04	README.md	Documentation	SCM Lead	v1.0.0
CI-05	scm-record.md	Documentation	SCM Lead	v1.0.0
CI-06	Test cases in the tests folder	Test Artifact	Reviewer	v1.0.0
CI-07	.gitignore	Configuration File	SCM Lead	v1.0.0
CI-08	Git repository and commit history	Version Control	SCM Lead	Maintained

3. Version Control

Git is used to track changes, maintain project history, and support collaboration among team members.

GitHub is used as the remote repository hosting platform.

The team follows a feature branch workflow to manage development activities and maintain the stability of the main branch.

4. Baseline Management

4.1 Initial Baseline

Item	Description
Baseline ID	BL-01
Baseline Version	v0.1.0
Date	2026-11-02
Included Changes	CR-01
Status	Approved

Description:

The initial baseline established the project structure, existing source code, project documentation, configuration files, and the implemented search feature.

4.2 Final Baseline

Item	Description
Baseline ID	BL-02
Baseline Version	v1.0.0
Date	2026-11-30
Included Changes	CR-01, CR-02, CR-03, CR-04
Git Tag	v1.0.0
Status	Approved

Description:

The final baseline represents the completed and integrated version of the Library Management System after implementing the planned change requests, resolving merge conflicts, completing code reviews, and performing final system testing.

5. Change Management

Changes to project files are managed using Git commits and change requests.

Each change is identified and tracked to maintain traceability throughout the development process.

Change Requests

Change Request	Description	Branch	Status
CR-01	Initial project implementation	main	Completed
CR-02	User interface improvements	feature/CR-02-ui	Completed
CR-03	Input validation improvements	feature/CR-03-validation	Completed
CR-04	Final feature improvement – Task Priority	feature/CR-04-final-improvement	Completed

Commit Message Convention

Meaningful commit messages are used to describe modifications.

Examples:

* feat: add library management feature
* fix: resolve book registration issue
* docs: update project documentation
* test: add test cases

6. Branching Strategy

Selected Branching Strategy

The team follows the Feature Branch Workflow.

Reason for Selection

* Each developer can work independently.
* The main branch remains stable.
* Features can be developed separately.
* Changes can be tested before merging.
* It supports teamwork and collaboration.
* Code reviews can be performed before integration.

Branch Details

Branch	Purpose
main	Stable integrated version of the application
feature/CR-02-ui	User interface development
feature/CR-03-validation	Input validation development
feature/CR-04-final-improvement	Final feature improvement

7. Merge, Merge Conflict and Conflict Resolution

During the integration of CR-02 and CR-03, a merge conflict was encountered.

Conflict Record

Item	Description
Conflict ID	CON-01
Related Changes	CR-02 and CR-03
Conflict Type	Merge Conflict
Resolution	Manually inspected and resolved
Testing	Application tested after resolution
Status	Resolved

Conflict Resolution Process

1. Identified the conflicting files.
2. Inspected the conflicting code sections.
3. Selected and combined the appropriate changes.
4. Removed Git conflict markers.
5. Saved the resolved files.
6. Tested the application.
7. Completed the merge into the main branch.

Conflict Resolution Status: PASS

8. Integration Testing

The application was tested after integrating CR-02 and CR-03 into the main branch.

Test Description	Result
Page loads successfully	PASS
User interface works correctly	PASS
Existing functionality works	PASS
CR-02 UI improvements	PASS
CR-03 validation functionality	PASS

Integration Testing Result: PASS

9. Pull Request and Code Review

Pull Requests were used to review and integrate changes into the main branch.

Pull Request Record

Item	Description
Pull Request ID	PR-01
Related Change Request	CR-04
Source Branch	feature/CR-04-final-improvement
Target Branch	main
Review Process	Code Review
Final Status	Approved and Merged

Code Review Activities

The reviewer examined the following areas:

Code Quality

* Code correctness.
* Readability and maintainability.
* Meaningful variable names.
* Unnecessary code changes.

SCM Compliance

* Correct branch usage.
* Change request traceability.
* Meaningful commit messages.
* Unintended files.

Testing

* Feature functionality.
* Input validation.
* Impact on existing functionality.

Review feedback was addressed by the developer, followed by another review. The changes were approved before merging.

10. Final System Testing

Final system testing was conducted after integrating the approved changes.

The testing covered the existing functionalities and the newly implemented CR-04 feature.

Testing Scope

* Add books.
* View books.
* Borrow books.
* Return books.
* Remove books.
* Search books.
* Input validation.
* Update statistics.
* CR-04 functionality.
* Regression testing.

Final Test Summary

Item	Result
Total Test Cases	12
Passed	12
Failed	0
Not Run	0
Success Rate	100%

Final Testing Result: PASS

Detailed results are maintained in:

docs/final-test-report.md

11. Final Baseline Creation

After completing the implementation, integration, code review, and final testing, the team established the final project baseline.

Baseline Details

* Baseline ID: BL-02
* Version: v1.0.0
* Git Tag: v1.0.0
* Description: Final SCM Practical Baseline
* Final Status: Approved

The annotated Git tag v1.0.0 was created and published to the GitHub repository to identify the final project version.

12. Team Responsibilities

Role	Responsibility
SCM Lead	Maintains Git repository, branching strategy, version control and SCM documentation.
Developers	Implement features, fix issues and maintain source code.
Reviewer	Reviews code, provides feedback and verifies changes.

13. Final Project Status

The Library Management System has completed the planned SCM activities.

The project includes:

* Initial project baseline (BL-01).
* Feature branch development.
* Change request management (CR-01 to CR-04).
* Merge and conflict resolution (CON-01).
* Pull Request and code review (PR-01).
* Review feedback and fixes.
* Final system and regression testing.
* Final baseline creation (BL-02).

Final SCM Summary

Item	Final Status
Change Requests	CR-01 to CR-04 Completed
Feature Branches	Completed
Merge Conflict	CON-01 Resolved
Pull Request	PR-01 Approved and Merged
Final Testing	PASS
Final Baseline	v1.0.0
Baseline ID	BL-02
Overall Project Status	Approved

⸻

Document: Software Configuration Management Record
Project: StudentTaskManagement – Library Management System
Final Version: v1.0.0
Baseline ID: BL-02
Final Status: APPROVED
