# MyTi Chat

MyTi Chat is a simple, real-time chat application built with Node.js, Express, MongoDB, and Socket.io. It features user registration, authentication, and a global chat room where users can exchange messages in real-time.

## Features

- **User Authentication**: Secure user registration and login system.
- **Real-time Chat**: Instant messaging using Socket.io.
- **Session Management**: Persistent sessions using `express-session` and `connect-mongo`.
- **Responsive Design**: Basic responsive layout using Bootstrap.

## Tech Stack

- **Backend**: Node.js, Express
- **Database**: MongoDB (with Mongoose ODM)
- **Real-time Engine**: Socket.io
- **Templating**: Hogan.js (compiled on the server)
- **Frontend**: HTML5, CSS3, jQuery, Bootstrap

## Prerequisites

Before running the application, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v6 or higher recommended)
- [MongoDB](https://www.mongodb.com/) (Ensure the MongoDB service is running)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd myti-chat
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Running the Application

1. Make sure your MongoDB instance is running locally on the default port (27017).

2. Start the server:
   ```bash
   npm start
   ```

3. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## Project Structure

- `app.js`: Main application entry point.
- `models/`: Mongoose data models (User).
- `public/`: Static assets (CSS, JS).
- `routes/`: Application routes and logic.
- `views/`: HTML templates and partials.

## Usage

1. **Register**: Create a new account by providing an email, username, and password.
2. **Login**: Log in with your email and password.
3. **Chat**: Once logged in, you will be redirected to the chat interface where you can send and receive messages from other connected users.
4. **Logout**: Click the "Logout" button to end your session.

## License

This project is licensed under the ISC License.
