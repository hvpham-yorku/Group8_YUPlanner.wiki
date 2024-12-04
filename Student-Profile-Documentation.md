# Student Profile

## Overview 

The Student Profile component has a key feature that allows students to choose their services through a navigation menu a sidebar. The sidebar serves as an access point for students to search their courses, drop or add courses, and view their progress. It was developed using React.js, designed to be reusable and responsive to ensure scalability for future updates. The components are integrated with the backend for the student to view their personal profile and ensure that navigation is simple and easy.

## Challenges

One challenge for me was using react-router-dom to create links and integrate other pages with the sidebar. Understanding how to route different pages while maintaining the sidebar’s functionality was confusing initially, but it was resolved by testing navigation.

# Search Courses

The Search Courses page allows students to efficiently filter and search through lists of courses. The feature includes dropdown menus to filter courses by session and department. These features were implemented using the React component library, Material UI for a comprehensive design. Once searched, the list of courses will be narrowed down to the one the student searches for in real time. The page will be integrated with backend MySQL data to deliver the list of courses. To enhance user experience, the search bar will let the user know if the course they searched is not found.

## Challenges

One challenge was filtering the courses by department first and then the search bar narrowing down the list. Implementing this required combining the backend data with the frontend filtering to ensure clean and efficient results.

# Drop Courses

The Drop Courses page allows students to effectively drop any course that they are no longer taking from the list of courses they are enrolled in. Once the student selects 'Drop' the course is removed from their list of enrolled courses. These features were implemented using the React component library and linked to the sidebar using 'react-router-dom'. The page will later be integrated with the backend SQL data to list all the enrolled courses. 

## Challenges
One challenge was connecting the 'Drop Courses' feature to the sidebar link for dropping courses. Implanting this required putting it under the 'issues' tab and working on it as a team.  

# View Student Schedule 

The ‘View Schedule’ page allows students to view their courses in a schedule format. These features were implemented using the React component library. The page will be integrated with the backend mySQL data to deliver the schedule using the list of courses. 

## Challenges
One challenge was being able to connect the ‘enrol’ button from the ‘Search Courses’ page to ‘View Schedule’ page so that students can directly add courses to their schedule layout. Implementing this required connecting multiple pages from the frontend to ensure results.

# Add Courses

The ‘Add courses’ feature appears as ‘enrol’ in the ‘Search Courses’ page. Students can click on the ‘enrol’ button which automatically adds the course to their system which appears in the ‘Drop Courses’ page allowing them to drop the course that they added and want to disenroll from. These features were implemented using the React component library and will be integrated into the backend using mySQL database. 

## Challenges
One challenge was connecting the frontend and hard coded portion of this page to the backend database which required using mySQL database and fixing bug issues.  


# Download Schedule

Students can download their schedule as a PDF file for future reference once they are satisfied with the layout of their courses which appear in the calendar view of the ‘View Schedule’ page. These features were implemented using the React component library and installing jsPDF and html2canvas and will be integrated into the backend using mySQL database. 

## Challenges
One challenge was making sure the downloaded PDF has the correct format of the schedule view. Initially the downloaded PDF displayed text in a vertical format, which was resolved using proper imports such as html2canvas and jsPDF. 

# Course Details

## Overview
The ` CourseDetails ` component is used to display detailed information about a specific course, including its sections, instructors, schedule, and location. The component utilizes the `Sidebar` component for navigation and material UI components to render the data in a structured and styled format.

## Components

### CourseDetails
The `CourseDetails` component is the main component that renders the course details page. It accepts the course code as a URL parameter and displays the corresponding course information. If the course is not found, it displays a “Course not found” message.

### Responsibilities:
- Fetching the `coursecode` from the URL using the `useParams` hook.
- Finding the course from a list of courses based on the backend database.
- Rendering the course details, including course name, description, sections, and instructor.
- Displaying each section’s details such as course type, day, time, duration, campus, and prerequisites.
- Allowing navigation back to the previous page using a “Back” button.
- Providing an “Enroll” button to enroll in the section.

### Sidebar
The `Sidebar` component is a navigation sidebar that is on the left side of the screen and provides navigation links for various sections of the app.

## Dependencies
- `react-router-dom`: for routing and handling URL parameters.
- `@mui/material`: for UI components for layout, styling, and functionality.

## Challenges
The challenges that I encountered was connecting the backend to the frontend of this page using MySQL database. Since I have limited experience with using MySQL, I had to teach my self how integrate the database into the frontend design without using hardcoded descriptions.

## Conclusion
This component provides an interactive and organized way to display detailed information about a specific course and its sections, allowing students to explore course details, check availability, and simulate enrollment in the course.




