# AuthFlow API

A secure RESTful Authentication API built with Node.js, Express, MongoDB, and JWT.
This project provides user registration, login authentication, password hashing, and protected routes using JSON Web Tokens.

## ✨ Features

* User Registration & Login System
* Password Hashing using bcrypt
* JWT Authentication & Authorization
* Protected Routes Middleware
* MongoDB Integration with Mongoose
* Environment Variables Support using dotenv
* Input Validation & Error Handling
* Clean REST API Architecture

---

# 🚀 Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT (jsonwebtoken)
* bcrypt
* dotenv

---

# 🔐 API Endpoints

## Register User

`POST /register`

Create a new user account with encrypted password storage.

## Login User

`POST /login`

Authenticate user credentials and generate JWT token.

## User Profile

`GET /profile`

Protected route that returns authenticated user data.

---

# ⚙️ Environment Variables

Create a `.env` file and add:

```env
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
PORT=3000
```

---

# ▶️ Run The Project

```bash
npm install
node index.js
```

Server will start on:

```bash
http://localhost:3000
```

