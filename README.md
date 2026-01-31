<div align="center">

# 🚀 Task Management System

### Complete MERN Stack Application

[![MongoDB](https://img.shields.io/badge/MongoDB-v6.0-brightgreen.svg)](https://www.mongodb.com/)
[![Express.js](https://img.shields.io/badge/Express.js-v5.0-blue.svg)](https://expressjs.com/)
[![React](https://img.shields.io/badge/React-v18+-61DAFB.svg)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-v14+-green.svg)](https://nodejs.org/)
[![License](https://img.shields.io/badge/license-ISC-blue.svg)](LICENSE)

**A modern, full-stack task management application built with the MERN stack (MongoDB, Express.js, React, Node.js) demonstrating professional development practices and clean architecture.**

[Features](#-features) •
[Architecture](#-system-architecture) •
[Installation](#-installation) •
[API Documentation](#-api-overview) •
[Demo](#-screenshots) •
[Author](#-author)

---

</div>

## 📌 Project Overview

This project showcases a **complete full-stack web application** built using the MERN stack. It demonstrates end-to-end development capabilities, from database design to a responsive user interface, with a robust RESTful API connecting them.

### 🎯 Purpose

This application is designed to demonstrate:

✅ **Full-Stack Development** - Complete MERN stack implementation
✅ **Clean Architecture** - MVC pattern with clear separation of concerns
✅ **RESTful API Design** - Professional API structure and endpoints
✅ **Modern UI/UX** - Responsive React interface with custom CSS
✅ **Real-World CRUD** - Practical Create, Read, Update, Delete operations
✅ **Production Practices** - Proper error handling, validation, and security
✅ **Scalable Code** - Modular structure for easy maintenance and extension

### 🎓 Perfect For

- **Portfolio Showcase** - Demonstrate full-stack capabilities to employers
- **Interview Preparation** - Ready-to-present project with complete documentation
- **Learning Reference** - Study modern MERN stack development patterns
- **Project Template** - Use as a foundation for similar applications
- **Skill Assessment** - Showcase understanding of full-stack development

---

## 🔗 Project Repositories

This project is split into two separate repositories for better organization:

| Repository | Technology Stack | Description | Link |
|------------|-----------------|-------------|------|
| **🎨 Frontend** | React + Custom CSS | User interface with modern design | [Task_Manager_Frontend](https://github.com/Vaibhav11566/Task_Manager_Frontend) |
| **⚙️ Backend** | Node.js + Express + MongoDB | RESTful API and database | [Task_Manager_Backend](https://github.com/Vaibhav11566/Task_Manager_Backend) |

---

## 🧩 System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   User Interface                         │
│                   (Web Browser)                          │
└───────────────────┬─────────────────────────────────────┘
                    │
                    │ HTTP Requests (JSON)
                    ↓
┌─────────────────────────────────────────────────────────┐
│                  Frontend Layer                          │
│                   React App                              │
│  ┌────────────────────────────────────────────────┐    │
│  │  Components  │  Pages  │  API Client  │  CSS   │    │
│  └────────────────────────────────────────────────┘    │
└───────────────────┬─────────────────────────────────────┘
                    │
                    │ REST API Calls
                    ↓
┌─────────────────────────────────────────────────────────┐
│                  Backend Layer                           │
│              Node.js + Express API                       │
│  ┌────────────────────────────────────────────────┐    │
│  │  Routes  │  Controllers  │  Models  │  Config  │    │
│  └────────────────────────────────────────────────┘    │
└───────────────────┬─────────────────────────────────────┘
                    │
                    │ Mongoose ODM
                    ↓
┌─────────────────────────────────────────────────────────┐
│                 Database Layer                           │
│                   MongoDB                                │
│              (Task Collections)                          │
└─────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

```
User Action (React) → API Call → Express Router → Controller →
Model → MongoDB → Response → Controller → JSON → React → UI Update
```

---

## ✨ Features

### 🎨 Frontend Features (React)

- ✅ **Modern & Responsive UI** - Clean interface that works on all devices
- ✅ **Task Table View** - Organized display of all tasks
- ✅ **Modal Forms** - Create and edit tasks in elegant modal dialogs
- ✅ **Search Functionality** - Real-time search by title or description
- ✅ **Attachment Support** - Handle different attachment types (link, image, file, document)
- ✅ **Status Indicators** - Visual feedback for task status (Active/Inactive)
- ✅ **Edit & Delete Actions** - Quick actions with confirmation dialogs
- ✅ **Custom CSS** - No UI framework dependency, fully custom styling
- ✅ **State Management** - Efficient React state handling
- ✅ **API Integration** - Clean separation with dedicated API client

### ⚙️ Backend Features (Node.js + Express)

- ✅ **RESTful API** - Clean, well-documented endpoints
- ✅ **CRUD Operations** - Complete task management functionality
- ✅ **MongoDB Integration** - Mongoose ODM for efficient database operations
- ✅ **Soft Delete** - Data preservation with isActive flag
- ✅ **Search & Filter** - Advanced query capabilities
- ✅ **Pagination** - Efficient data loading
- ✅ **Sorting** - Flexible sorting by any field
- ✅ **Input Validation** - Multi-layer validation (controller + schema)
- ✅ **Error Handling** - Consistent error responses
- ✅ **Health Check** - API and database monitoring endpoint
- ✅ **CORS Enabled** - Cross-origin requests configured
- ✅ **Environment Config** - Secure configuration management

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|------------|---------|
| **React** | UI library for building interactive interfaces |
| **JavaScript (ES6+)** | Modern JavaScript features |
| **Custom CSS** | Styling without framework dependencies |
| **Fetch API** | HTTP requests to backend |

### Backend

| Technology | Purpose |
|------------|---------|
| **Node.js** | JavaScript runtime environment |
| **Express.js** | Web application framework |
| **MongoDB** | NoSQL database |
| **Mongoose** | MongoDB object modeling (ODM) |
| **dotenv** | Environment variable management |
| **CORS** | Cross-origin resource sharing |

---

## 📁 Project Structure

### Frontend Structure
```
frontend/
├── public/
│   └── index.html
├── src/
│   ├── api/
│   │   └── taskApi.js          # API client for backend calls
│   ├── components/
│   │   ├── TaskList.js         # Task display component
│   │   ├── TaskForm.js         # Create/Edit form
│   │   ├── SearchBar.js        # Search component
│   │   └── Modal.js            # Modal dialog component
│   ├── pages/
│   │   └── HomePage.js         # Main page
│   ├── App.js                  # Root component
│   ├── App.css                 # Global styles
│   └── index.js                # Entry point
├── package.json
└── README.md
```

### Backend Structure
```
backend/
├── src/
│   ├── app.js                  # Application entry point
│   ├── config/
│   │   └── database.js         # MongoDB connection
│   ├── models/
│   │   └── Task.js             # Task schema/model
│   ├── controllers/
│   │   └── task.js             # Business logic
│   └── routes/
│       └── task.js             # API routes
├── .env                        # Environment variables
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Installation

### Prerequisites

Before you begin, ensure you have installed:

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v6.0 or higher) - [Download](https://www.mongodb.com/try/download/community)
- **npm** or **yarn** - Comes with Node.js
- **Git** - For cloning repositories

---

### Backend Setup

#### 1️⃣ Clone Backend Repository
```bash
git clone https://github.com/Vaibhav11566/Task_Manager_Backend.git
cd Task_Manager_Backend
```

#### 2️⃣ Install Backend Dependencies
```bash
npm install
```

#### 3️⃣ Configure Environment Variables
Create a `.env` file in the backend root directory:
```env
MONGO_URI=mongodb://127.0.0.1:27017/task_management_db
PORT=5001
NODE_ENV=development
```

#### 4️⃣ Start MongoDB
Ensure MongoDB is running:
```bash
# macOS (Homebrew)
brew services start mongodb-community

# Windows
net start MongoDB

# Linux
sudo systemctl start mongod

# Verify MongoDB is running
mongosh
```

#### 5️⃣ Run Backend Server
```bash
# Production mode
npm start

# Development mode (with auto-reload)
npx nodemon src/app.js
```

Backend will run on: **http://localhost:5001**

#### 6️⃣ Verify Backend
```bash
curl http://localhost:5001/health
```

Expected response:
```json
{
  "status": "OK",
  "database": "Connected ✅",
  "uptime": 1.234
}
```

---

### Frontend Setup

#### 1️⃣ Clone Frontend Repository
```bash
git clone https://github.com/Vaibhav11566/Task_Manager_Frontend.git
cd Task_Manager_Frontend
```

#### 2️⃣ Install Frontend Dependencies
```bash
npm install
```

#### 3️⃣ Configure API URL (if needed)
Update the API base URL in `src/api/taskApi.js` if your backend runs on a different port:
```javascript
const API_BASE_URL = 'http://localhost:5001/api';
```

#### 4️⃣ Run Frontend Server
```bash
npm start
```

Frontend will run on: **http://localhost:3000**

The browser will automatically open the application.

---

### 🎉 Complete Setup Verification

Once both servers are running:

| Service | URL | Status Check |
|---------|-----|--------------|
| **Frontend** | http://localhost:3000 | Open in browser |
| **Backend API** | http://localhost:5001 | Visit http://localhost:5001/ |
| **Health Check** | http://localhost:5001/health | Should return OK |
| **MongoDB** | mongodb://127.0.0.1:27017 | Use `mongosh` to verify |

---

## 📚 API Overview

### Base URL
```
http://localhost:5001/api
```

### Available Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| **GET** | `/` | API documentation and info |
| **GET** | `/health` | Health check & database status |
| **POST** | `/tasks` | Create a new task |
| **GET** | `/tasks` | Get all tasks (supports search, pagination, sorting) |
| **GET** | `/tasks?id={taskId}` | Get a single task by ID |
| **PUT** | `/tasks/:id` | Update a task |
| **DELETE** | `/tasks/:id` | Soft delete a task |

### Sample API Request

#### Create a Task
```bash
curl -X POST http://localhost:5001/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete MERN Project",
    "description": "Finish frontend and backend integration",
    "dueDate": "2026-02-10T00:00:00.000Z",
    "attachment": {
      "type": "link",
      "url": "https://github.com/Vaibhav11566",
      "filename": "project-link"
    }
  }'
```

#### Response
```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "_id": "65b9c1234567890abcdef123",
    "title": "Complete MERN Project",
    "description": "Finish frontend and backend integration",
    "dueDate": "2026-02-10T00:00:00.000Z",
    "attachment": {
      "type": "link",
      "url": "https://github.com/Vaibhav11566",
      "filename": "project-link"
    },
    "isActive": true,
    "createdAt": "2026-02-01T10:30:00.000Z",
    "updatedAt": "2026-02-01T10:30:00.000Z"
  }
}
```

For complete API documentation, see the [Backend README](https://github.com/Vaibhav11566/Task_Manager_Backend/blob/main/README.md).

---

## 📸 Screenshots

### Application Interface

> **Note:** Add screenshots of your application here:
> - Main task list view
> - Create task modal
> - Edit task modal
> - Search functionality
> - Mobile responsive view

```
[Screenshot 1: Task List View]
[Screenshot 2: Create Task Modal]
[Screenshot 3: Edit Task Form]
[Screenshot 4: Mobile View]
```

---

## 🧪 Testing the Application

### Manual Testing Flow

1. **Start Backend** - Ensure API is running on port 5001
2. **Start Frontend** - Launch React app on port 3000
3. **Create a Task** - Click "Add Task" button, fill the form, submit
4. **View Tasks** - See tasks displayed in the table
5. **Search Tasks** - Use search bar to filter tasks
6. **Edit Task** - Click edit icon, modify task, save
7. **Delete Task** - Click delete icon, confirm deletion
8. **Verify Database** - Use MongoDB Compass to check data

### Testing Tools

- **Frontend**: Browser DevTools, React DevTools
- **Backend**: Postman, Insomnia, cURL
- **Database**: MongoDB Compass, mongosh CLI

---

## 🎨 Key Implementation Details

### Frontend Highlights

- **Component-Based Architecture** - Reusable React components
- **State Management** - Efficient use of React hooks (useState, useEffect)
- **API Integration** - Centralized API client with error handling
- **Responsive Design** - Mobile-first CSS approach
- **User Experience** - Loading states, error messages, confirmations

### Backend Highlights

- **MVC Architecture** - Clear separation: Routes → Controllers → Models
- **Data Validation** - Both controller-level and schema-level validation
- **Error Handling** - Centralized error handler with consistent responses
- **Security** - CORS configuration, environment variables
- **Database Design** - Efficient schema with indexes and soft deletes

---

## 🔮 Future Enhancements

Potential features for expansion:

### Authentication & Authorization
- 🔐 User registration and login
- 🎫 JWT token-based authentication
- 👥 Role-based access control (Admin, User)

### Advanced Features
- 🏷️ Task categories and tags
- 📊 Dashboard with analytics
- 📧 Email notifications for deadlines
- 🔔 Real-time updates with WebSocket
- 📱 Mobile app (React Native)
- ☁️ Cloud file storage (AWS S3, Cloudinary)

### Technical Improvements
- ✅ Unit and integration tests (Jest, React Testing Library)
- 🚀 Deployment (Heroku, Vercel, AWS)
- 📝 API documentation (Swagger/OpenAPI)
- 🔄 CI/CD pipeline (GitHub Actions)
- 🐳 Docker containerization
- 📈 Performance monitoring

---

## 💡 Why This Project Stands Out

### Demonstrates Professional Skills

✅ **Full-Stack Expertise** - Complete ownership of frontend and backend
✅ **Modern Stack** - Uses current industry-standard technologies
✅ **Clean Code** - Follows best practices and coding standards
✅ **Scalable Architecture** - Built to grow with additional features
✅ **Documentation** - Comprehensive README and code comments
✅ **Version Control** - Proper Git workflow and repository management
✅ **Problem Solving** - Real-world challenges solved (CORS, state management, etc.)

### Production-Ready Features

- Environment-based configuration
- Error handling and validation
- Soft delete for data integrity
- Health check endpoints
- Responsive user interface
- Clean API design

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### For Backend
1. Fork [Task_Manager_Backend](https://github.com/Vaibhav11566/Task_Manager_Backend)
2. Create feature branch (`git checkout -b feature/BackendFeature`)
3. Commit changes (`git commit -m 'Add BackendFeature'`)
4. Push to branch (`git push origin feature/BackendFeature`)
5. Open a Pull Request

### For Frontend
1. Fork [Task_Manager_Frontend](https://github.com/Vaibhav11566/Task_Manager_Frontend)
2. Create feature branch (`git checkout -b feature/FrontendFeature`)
3. Commit changes (`git commit -m 'Add FrontendFeature'`)
4. Push to branch (`git push origin feature/FrontendFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **ISC License** - free to use for learning, portfolio, and personal projects.

---

## 👨‍💻 Author

<div align="center">

### Vaibhav Dabral
**Full Stack MERN Developer**

[![GitHub](https://img.shields.io/badge/GitHub-Vaibhav11566-black?style=flat&logo=github)](https://github.com/Vaibhav11566)

**Project Links:**
- 🎨 [Frontend Repository](https://github.com/Vaibhav11566/Task_Manager_Frontend)
- ⚙️ [Backend Repository](https://github.com/Vaibhav11566/Task_Manager_Backend)

</div>

---

## 💬 Support & Feedback

### Need Help?

- 🐛 **Found a bug?** [Open an issue](https://github.com/Vaibhav11566/Task_Manager_Backend/issues)
- 💡 **Have a suggestion?** [Start a discussion](https://github.com/Vaibhav11566/Task_Manager_Backend/discussions)
- ⭐ **Like the project?** Give it a star on GitHub!

### Connect

- 📧 Email: [Your Email]
- 💼 LinkedIn: [Your LinkedIn]
- 🌐 Portfolio: [Your Portfolio Website]

---

## 🙏 Acknowledgments

- **MERN Stack Community** - For excellent documentation and resources
- **MongoDB** - Powerful NoSQL database
- **Express.js** - Fast and minimalist web framework
- **React** - Component-based UI library
- **Node.js** - JavaScript runtime environment

---

<div align="center">

### ⭐ Star this project if you found it helpful!

**Built with ❤️ by [Vaibhav Dabral](https://github.com/Vaibhav11566)**

**Perfect for portfolio, interviews, and learning MERN stack development**

---

*This project demonstrates professional full-stack development practices and is suitable for showcasing in interviews and portfolios.*

</div>
