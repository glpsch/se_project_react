# WTWR (What to Wear?)

## About the project

The idea of the application is pretty simple - we make a call to an API, which then responds with the daily weather forecast. We collect the weather data, process it, and then based on the forecast, we recommend suitable clothing to the user.

## Links

- [Project Pitch Video](https://drive.google.com/file/d/1xiu3OVPu4u-iwj2VboMx-CKsyjisDBK9/view) Here I present the project and talk about some challenges I faced 

- [Figma Design](https://www.figma.com/file/DTojSwldenF9UPKQZd6RRb/Sprint-10%3A-WTWR)

- [Github pages](https://glpsch.github.io/se_project_react/)

The project is currently in development

## Current version specifics:

### Features

- Fetches current weather data and location information from the OpenWeather API.
- Displays the current temperature and weather conditions (both in numbers and visuals).
- Switches the displayed temperature between Fahrenheit and Celsius (Fahrenheit by default).
- Filters clothing recommendations based on the current weather (`hot`, `warm`, or `cold`).
- Loads clothing items from a local mock server, and can add or delete them.
- Includes a profile page with the current user's clothes.
- Includes a reusable modal system for:
  - Adding new clothing items
  - Viewing item details
  - Confirming item deletion
- Supports closing modals via:
  - Close button
  - Escape key
  - Clicking outside the modal
- Responsive interface built with React and Vite.

### Technologies

- React
- React Router
- Vite
- JavaScript (ES6+)
- OpenWeather API
- CSS

### Future Improvements

- Responsive design
- Like/favorite items
- User authentication
- Backend integration for persistent data storage
