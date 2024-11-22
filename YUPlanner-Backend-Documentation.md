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

## Usage

To use these components, ensure that the Spring Boot application is properly configured with the necessary dependencies for Spring Data JPA and other required libraries. The controllers will handle HTTP requests and interact with the service classes, which in turn will perform database operations using the repository interfaces.