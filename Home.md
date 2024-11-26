# GitHub Rules
## Implementation rules
* Work will be done in branches stemmed from user stories. Never commit directly to main, only pull branches.
* Descriptive title and descriptions when making commits.
* Code must be reviewed by one of the approved reviewers before being merged.
* Comment code when appropriate
## Issue Rules
* User stories must be entered in the following format: "US: Title"
* Tasks must be entered in the following format: "TK: Title"
* Acceptance tests must be entered in the following format: "AT - Sprint#.Test#: Title"
* Issues must be defined with the appropriate labels
***
# Team Members

Francois: Full stack developer, Team lead

Haichuan: Lead frontend developer, UI designer

Hoang vu: Front end developer

Varun: Lead backend developer

Ayman: Backend developer, database specialist

Jeremie: Backend developer, SCRUM master

Jeffrey: Backend developer
***
# Static Analysis Tool

ESLint is a static analysis tool for TypeScript and JavaScript. In our case, we used it for our JavaScript files. 

* ESLint has been integrated into our CI/CD Pipeline. It will automatically check every code commits to ensure they fit our code standards.
* The tool provides an automated code check feature to instantly provide feedback to the developers.
* Also provides a manual check for whenever a developer needs to identify issues.

# ESLint Guidelines

ESLint is used to check for the following errors:

* Common coding errors. (undeclared variables, syntax mistakes, unused variables, etc.)
* Prevent potential bugs such as improper usage of == and ===.
* Enforce a determined code style such as four spaces for tabulation or prioritize “ over ‘.
***
# User Stories
1. As a user, I want to be able to log out of my account at the end of my session
2. As a user, I can change my password if I forgot it.
3. As an instructor, I can modify existing teams.
4. As an instructor, I want to import a list of students from a CSV file.
5. As a user, I want to be able to log in as a student or as a instructor
6. As an instructor, I want to be able to create a new team and assign students to them.
7. As an instructor, I want to be able to see all the teams and the students in them as well as a list of all the students with their corresponding team.
8. As a student, I want to be able to leave a review for my teammates.
9. As an instructor, I want to be able to see the reviews left by students in summary and detailed view.
10. As an instructor, I want to be able to choose how to sort the review results.
11. As a user, I should be able to message other users through email

