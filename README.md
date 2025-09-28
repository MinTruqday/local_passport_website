# Local Passport Website

This project demonstrates a website authentication system using Passport.js with a local strategy in Node.js and Express. It includes user registration, login, session management, and EJS-based views.

## Features
- Local authentication with Passport.js
- User registration and login
- Session-based authentication
- EJS views for login, registration, and profile

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the server:
   ```bash
   node app.js
   ```
3. Access the app at `http://localhost:3000`

## Project Structure
- `app.js`: Main application file
- `config/passport.js`: Passport configuration
- `models/User.js`: User model
- `routes/auth.js`: Authentication routes
- `views/`: EJS templates for login, registration, and profile
- `package.json`: Project dependencies

## License

## Results

Below are screenshots from the `public/results` folder:

### Login
![Login](public/results/login.png)

### Logout
![Logout](public/results/logout.png)

### Profile
![Profile](public/results/profile.png)

### Register
![Register](public/results/register.png)

MIT
