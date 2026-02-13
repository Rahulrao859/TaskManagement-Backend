# TaskFlow Backend

Backend API for TaskFlow task management application built with Node.js, Express, and MongoDB.

## Features

- ✅ User authentication (Register, Login, JWT)
- ✅ Task CRUD operations
- ✅ Protected routes with JWT middleware
- ✅ MongoDB database integration
- ✅ Input validation
- ✅ Error handling

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs

## Installation

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables in `.env`:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
NODE_ENV=development
```

3. Make sure MongoDB is running locally or update `MONGODB_URI` with your MongoDB Atlas connection string.

## Running the Server

Development mode (with auto-reload):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (Protected)

### Tasks
- `GET /api/tasks` - Get all tasks for logged in user (Protected)
- `GET /api/tasks?status=pending` - Filter tasks by status (Protected)
- `POST /api/tasks` - Create new task (Protected)
- `GET /api/tasks/:id` - Get single task (Protected)
- `PUT /api/tasks/:id` - Update task (Protected)
- `DELETE /api/tasks/:id` - Delete task (Protected)

### Health Check
- `GET /api/health` - Server health check

## Project Structure

```
Backend/
├── src/
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js  # Authentication logic
│   │   └── taskController.js  # Task CRUD logic
│   ├── middleware/
│   │   └── auth.js            # JWT authentication middleware
│   ├── models/
│   │   ├── User.js            # User model
│   │   └── Task.js            # Task model
│   ├── routes/
│   │   ├── authRoutes.js      # Auth routes
│   │   └── taskRoutes.js      # Task routes
│   └── server.js              # Main server file
├── .env
├── .gitignore
└── package.json
```

## Usage with Frontend

The backend is configured to work with the TaskFlow frontend. Make sure:
1. Backend runs on port 5000
2. Frontend `.env` has `VITE_API_URL=http://localhost:5000/api`
3. MongoDB is running

Start both servers:
```bash
# In Backend folder
npm run dev

# In Frontend folder (separate terminal)
npm run dev
```

## License

ISC
