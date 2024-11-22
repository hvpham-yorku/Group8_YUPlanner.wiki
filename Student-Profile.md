# Student Profile

## Overview 

The Student Profile component has a key feature that allows students to choose their services through a navigation menu a sidebar. The sidebar serves as an access point for students to search their courses, drop or add courses, and view their progress. It was developed using React.js, designed to be reusable and responsive to ensure scalability for future updates. The components are integrated with the backend for the student to view their personal profile and ensure that navigation is simple and easy.

## Challenges

One challenge for me was using react-router-dom to create links and integrate other pages with the sidebar. Understanding how to route different pages while maintaining the sidebar’s functionality was confusing initially, but it was resolved by testing navigation.

## Search Courses

The Search Courses page allows students to efficiently filter and search through lists of courses. The feature includes dropdown menus to filter courses by session and department. These features were implemented using the React component library, Material UI for a comprehensive design. Once searched, the list of courses will be narrowed down to the one the student searches for in real time. The page will be integrated with backend MySQL data to deliver the list of courses. To enhance user experience, the search bar will let the user know if the course they searched is not found.

## Challenges

One challenge was filtering the courses by department first and then the search bar narrowing down the list. Implementing this required combining the backend data with the frontend filtering to ensure clean and efficient results.
