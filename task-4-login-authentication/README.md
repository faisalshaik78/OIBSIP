# Login & Registration System

A learning project built with **Node.js and Express** to practice user registration, login, session handling, and protected routes.

## Features

- User registration and login
- Input and password validation
- Password hashing with bcrypt
- Session-based authentication
- Protected dashboard access
- Logout and session destruction

## Tech Stack

- Node.js
- Express.js
- express-session
- bcrypt
- HTML, CSS and JavaScript

## Run Locally

1. Install [Node.js](https://nodejs.org/).
2. Open a terminal in this folder.
3. Install dependencies and start the server:

   ```bash
   npm install
   npm start
   ```

4. Open `http://localhost:3000` in your browser.

## Project Structure

The project includes the Express server, frontend files in the `public` folder, and the npm package files.

## What I Practiced

- Creating registration and login flows
- Validating user input
- Hashing passwords with bcrypt
- Managing sessions with Express
- Restricting access to protected pages

## Security Note

This is a practice project, not a production-ready authentication service. Use fictional test credentials only. Before production use, configure a strong session secret through environment variables, secure cookies over HTTPS, rate limiting, CSRF protection, and persistent database storage.

## Author

**Shaik Faisal** · [GitHub](https://github.com/faisalshaik78)
