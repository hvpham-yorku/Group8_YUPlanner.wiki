### Login Page Documentation

## Overview

The Login Page consists of three main components:
1. `Login` - The main page component that renders the login interface.
2. `LoginTextField` - A component that renders the login form with username and password fields.
3. `LoginSignUpButtons` - A component that renders the Sign In and Sign Up buttons.

## Components

### Login

**File Path:** `/C:/Users/silwa/Documents/GitHub/project-group_8/frontend/yuplanner/src/pages/login.js`

The `Login` component is responsible for rendering the main login page. It includes a title and a form for user login. The component uses inline styles to set the background color, height, and layout of the page. The title "YUPlanner" is styled with white color, a specific font family, padding, text shadow, text alignment, and font size. Below the title, the `LoginTextField` component is rendered to display the login form.

### LoginTextField

**File Path:** `/c:/Users/silwa/Documents/GitHub/project-group_8/frontend/yuplanner/src/components/LoginTextField.js`

The `LoginTextField` component renders the login form, which includes fields for the username and password. It uses Material-UI components such as `Box`, `TextField`, `Container`, and `Paper` for layout and styling. The password field includes an icon button to toggle the visibility of the password. The component maintains a state variable `showPassword` to manage the visibility of the password. The `LoginSignUpButtons` component is included at the bottom of the form to provide Sign In and Sign Up buttons.

### LoginSignUpButtons

**File Path:** `/c:/Users/silwa/Documents/GitHub/project-group_8/frontend/yuplanner/src/components/LoginSignUpButtons.js`

The `LoginSignUpButtons` component renders two buttons: Sign In and Sign Up. It uses Material-UI's `Stack` and `Button` components for layout and styling. The component uses the `useNavigate` hook from `react-router-dom` to navigate to different pages when the buttons are clicked. The `handleSignInClick` function navigates to the student profile page, while the `handleSignUpClick` function navigates to the signup page.

## Usage

To use these components, import and render the `Login` component in your application. The `Login` component will handle rendering the login page with the necessary form fields and buttons. Here is an example of how to use the `Login` component in your application:

```javascript
import Login from './pages/login';

function App() {
  return (
    <div className="App">
      <Login />
    </div>
  );
}

export default App;
```

This setup ensures that the login page is displayed when the `App` component is rendered. The `Login` component will include the title, login form, and buttons for user interaction.