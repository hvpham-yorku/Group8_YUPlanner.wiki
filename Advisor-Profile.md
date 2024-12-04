# Advisior Profile
## Overview
The Advisor Profile of the YUPlanner application is intended to help academic advisers manage student information and course offers. It offers features including browsing student profiles, finding courses, and obtaining advisor-specific services.

The important features are:

**Advisor Dashboard:** A consolidated location where advisors may access multiple services.
**Student Management:** Browse and search for student profiles and registered courses.
**Course Search:** Find and filter courses by department, session, and keywords.

##  Components
### AdvisorSidebar
The AdvisorSidebar component provides a navigation menu for advisors, allowing quick access to different sections of the interface.

### File Location: 
src/components/AdvisorSidebar.js

### Features
* Displays the advisor's profile picture, name, and ID.
* Navigation links to:
- View Students
- Search Courses
* Click the Sign Out button to log out of the application.

## AdvisorViewStudents
The AdvisorViewStudents component allows advisors to search for students by name or student number and view their enrolled courses.

### File Location: 
src/pages/AdvisorViewStudents.js

### Features
* Fetches student data from the backend API.
* Provides a search bar to filter students.
* Displays a table of students with their names, student numbers, and courses.

## AdvisorViewCourses
The AdvisorViewCourses component enables advisors to search and filter courses based on session, department, and keywords.

### File Location: 
src/pages/AdvisorViewCourses.js

### Features
* Fetches course data from the backend API.
* Allows filtering courses by session and department.
* Provides a search bar to filter courses by course code or title.
* Displays a table of courses with details such as course code, title, instructor, and term

## AdvisorProfile
The AdvisorProfile component serves as the main dashboard for advisors after logging in.

### File Location: 
src/pages/AdvisorProfile.js

### Features
* Displays a welcome message to the advisor.
* Includes the AdvisorSidebar for navigation.
