### YUPlanner Backend Documentation

## Overview

The YUPlanner backend consists of several main components:
1. `Repositories` - Interfaces for database operations.
2. `Models` - Entity classes representing the database schema.
3. `Controllers` - REST controllers for handling HTTP requests.
4. `Services` - Service classes for business logic.

## Components

### Repositories

The repository interfaces extend `JpaRepository` to provide CRUD operations for the entities.

#### courseRepository

The `courseRepository` interface handles database operations for the `course` entity.

#### advisorRepository

The `advisorRepository` interface handles database operations for the `advisor` entity.

#### professorRepository

The `professorRepository` interface handles database operations for the `professor` entity.

#### studentRepository

The `studentRepository` interface handles database operations for the `student` entity.

### Models

The model classes represent the database schema and are annotated with JPA annotations.

#### student

The `student` class represents the student entity with fields such as `id`, `userid`, `firstname`, `lastname`, `username`, `password`, and `courses`.

#### professor

The `professor` class represents the professor entity with fields such as `id`, `userid`, `firstname`, `lastname`, `username`, `password`, and `courses`.

#### course

The `course` class represents the course entity with fields such as `id`, `coursecode`, `dept`, `coursename`, `courseday`, `coursetime`, `courseduration`, `courselocation`, `coursecampus`, `courseprerequisites`, `courseinstructor`, `courseterm`, `coursesection`, and `coursetype`.

#### advisor

The `advisor` class represents the advisor entity with fields such as `id`, `userid`, `firstname`, `lastname`, `username`, `password`, and `students`.

### Controllers

The controller classes handle HTTP requests and map them to service methods.

#### studentController

The `studentController` class handles requests related to students. It includes endpoints for adding a new student, retrieving all students, and finding a specific student.

#### professorController

The `professorController` class handles requests related to professors. It includes endpoints for adding a new professor and retrieving all professors.

#### courseController

The `courseController` class handles requests related to courses. It includes endpoints for adding a new course and retrieving all courses.

#### advisorController

The `advisorController` class handles requests related to advisors. It includes endpoints for adding a new advisor and retrieving all advisors.

### Services

The service classes contain business logic and interact with the repositories.

#### studentService

The `studentService` class provides methods for saving a student, retrieving all students, and finding a specific student.

#### professorService

The `professorService` class provides methods for saving a professor and retrieving all professors.

#### courseService

The `courseService` class provides methods for saving a course and retrieving all courses.

#### advisorService

The `advisorService` class provides methods for saving an advisor and retrieving all advisors.

#### Usage

To use these components, ensure that the Spring Boot application is properly configured with the necessary dependencies for Spring Data JPA and other required libraries. The controllers will handle HTTP requests and interact with the service classes, which in turn will perform database operations using the repository interfaces.

#### Login Backend
The login page allows users to sign in and redirects them to the correct page according to whether they are a student or professor. The login page first checks if the user is a student or professor and then fetches the backend to check if the credentials the user inputted is correct. If the credentials are correct they are redirected to the next page depending on which type of user they are. The login page is easy and simple to use for users, whether they are a student or professor. These features were implemented using spring boot so that they were able to access the backend.

#### Challenges
One challenge for me was to correctly check if the user was a student or professor and then fetch the backend to check if the credentials were correct. After testing I was able to resolve the issue and now the user is able to sign in correctly whether they are a student or professor 

#### Search Courses Backend
The search courses allows students to filter and search courses from the database (MySQL). Students are able to view the list of courses in the database and they can use the drop down to filter courses based on department. Users can also search courses based on the name and course code. These features were implemented using spring boot so that they were able to access the backend.

#### Challenges
One challenge I faced was getting the data from the database to show up. To find this issue I needed to use the getAll Get method from the backend to get the courses and display them. After testing I was able to resolve this issue.

#### View Courses Backend
The Course Details page allows students to view information about a course such as their instructor, time, duration etc. Students are able to access the Course Details when they click in a course from the Search Courses page. The SearchCourse and CourseDetails page used a function called param to get the course code from the SearchCourse page to the CourseDetails page. Once the course code was received I used spring boot to access the database and a GET Method which searched the course table to find the course code that matched and get the corresponding course info. Once received the course details would be displayed in a table. To implement this code both react and spring boot were used to connect the backend to the frontend .

#### Challenges
One challenge was getting the param function in the CourseDetails page to get the course code from the search course page, I was constantly getting a fetch 400 error. To resolve this issue I had to change some components in the App.js page.






