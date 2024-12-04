### Professor Profile Page Documentation

## Overview

The Professor Profile Page consists of two main components:
1. `ProfessorProfile` - The main page component that renders the professor's profile interface.
2. `ProfessorSidebar` - A component that renders the sidebar with navigation links and profile details.

## Components

### ProfessorProfile

The `ProfessorProfile` component is responsible for rendering the main profile page for professors. It includes a sidebar and a main content area. The sidebar is rendered using the `ProfessorSidebar` component, and the main content area includes a welcome message and instructions for the professor. The component uses inline styles to set the layout of the page, ensuring that the sidebar and main content are displayed side by side.

### ProfessorSidebar

The `ProfessorSidebar` component renders the sidebar for the professor's profile page. It includes the following sections:
- **Profile Section**: Displays the professor's profile picture, name, and ID. The profile picture and name are clickable links that navigate to the professor's profile page.
- **Sidebar Menu**: Contains navigation links for managing courses and viewing student reviews.
- **Sign Out Button**: A button that allows the professor to sign out and navigate to the login page.

The component uses Material-UI components such as `Avatar` and `Button` for styling and layout. It also uses the `Link` component from `react-router-dom` for navigation.

## Usage

To use these components, import and render the `ProfessorProfile` component in your application. The `ProfessorProfile` component will handle rendering the profile page with the sidebar and main content area. Here is an example of how to use the `ProfessorProfile` component in your application:

```javascript
import ProfessorProfile from './pages/ProfessorProfile';

function App() {
  return (
    <div className="App">
      <ProfessorProfile />
    </div>
  );
}

export default App;
```

This setup ensures that the professor's profile page is displayed when the `App` component is rendered. The `ProfessorProfile` component will include the sidebar with navigation links and the main content area with a welcome message and instructions.

## Components
## Professor Profile Management:

### EditProfessorProfile Component:
*Displays the professor's current details (fetched from the backend).
*Allows updates to fields like name, username, password, and courses.
*Updates are sent via a PUT request to the backend.
## Course Management:

### ManageCourses Component:
*Fetches all courses and displays them in a table.
*Allows adding, editing, and deleting courses using modals (AddCourseModal and EditCourseModal).
*Interacts with the backend through API endpoints for CRUD operations.
*ManageCoursesTable Component:
*Displays a table of courses with action buttons for editing and deleting.

