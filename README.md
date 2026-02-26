# Task Management Application

A production-ready Task Management Application built with React, Node.js, and MongoDB.

## Features
- User Registration & Login
- JWT-based authentication with secure HTTP-only cookies
- CRUD operations for tasks (Title, Description, Status, Created Date)
- Task Authorization (Users only access their own tasks)
- Pagination, Filtering (by status), and Searching (by title)
- Payload Encryption (AES) for sensitive data in transit
- Clean and responsive UI using Tailwind CSS

## Architecture
- **Backend**: Node.js with Express, MongoDB/Mongoose
- **Frontend**: React with TypeScript, Vite, Tailwind CSS
- **Security**: 
  - Passwords hashed using `bcryptjs`
  - JWT for session management
  - HTTP-only cookies to prevent XSS-based token theft
  - `crypto-js` for AES encryption of request/response payloads
  - `helmet` for secure HTTP headers
  - Input validation and structured error handling

## Setup Instructions

### Prerequisites
- Node.js (v18+)
- MongoDB (Local or Atlas)

### Backend Setup
1. Navigate to `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file based on `.env.example`:
   ```env
   PORT=5001
   MONGODB_URI=mongodb://localhost:27017/taskmanager
   JWT_SECRET=your_jwt_secret_key
   ENCRYPTION_KEY=your_32_char_encryption_key
   NODE_ENV=development
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

### Frontend Setup
1. Navigate to `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## API Documentation

### Auth
- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Login and get cookie
- `POST /api/users/logout` - Logout and clear cookie
- `GET /api/users/profile` - Get current user profile

### Tasks
- `GET /api/tasks` - Get all tasks (supports query params: `keyword`, `status`, `pageNumber`)
- `GET /api/tasks/:id` - Get task by ID
- `POST /api/tasks` - Create a new task
- `PUT /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task

### Payload Encryption Note
All `POST` and `PUT` requests expect a JSON body with a `payload` field containing the AES-encrypted data. Similarly, responses contain a `payload` field with encrypted data.
