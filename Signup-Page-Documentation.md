### Signup Page Documentation

## Overview

The Signup Page consists of three main components:
1. `Signup` - The main page component that renders the signup interface.
2. `SignupTextField` - A component that renders the signup form with various input fields.
3. `CreateAccountButton` - A component that renders the button to create a new account.

## Components

### Signup

The `Signup` component is responsible for rendering the main signup page. It includes a title and a form for user signup. The component uses inline styles to set the background color, height, and layout of the page. The title "YUPlanner" is styled with white color, a specific font family, padding, text shadow, text alignment, and font size. Below the title, a welcome message is displayed, and the `SignupTextField` component is rendered to display the signup form.

### SignupTextField

The `SignupTextField` component renders the signup form, which includes fields for the first name, last name, account type, ID number, email, and password. It uses Material-UI components such as `Box`, `TextField`, `MenuItem`, `Container`, and `Paper` for layout and styling. The component maintains state variables for each input field to manage their values. The `CreateAccountButton` component is included at the bottom of the form to provide a button for creating a new account.

### CreateAccountButton

The `CreateAccountButton` component renders a button to create a new account. It uses Material-UI's `Stack` and `Button` components for layout and styling. The component uses the `useNavigate` hook from `react-router-dom` to navigate to the login page after the account is created. The `handleCreateAccountClick` function handles the button click event, sends a POST request to the appropriate endpoint based on the account type, and navigates to the login page upon successful account creation.

## Usage

To use these components, import and render the `Signup` component in your application. The `Signup` component will handle rendering the signup page with the necessary form fields and button. Here is an example of how to use the `Signup` component in your application:

```javascript
import Signup from './pages/signup';

function App() {
  return (
    <div className="App">
      <Signup />
    </div>
  );
}

export default App;
```

This setup ensures that the signup page is displayed when the `App` component is rendered. The `Signup` component will include the title, welcome message, signup form, and button for user interaction.