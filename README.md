# 🎓 Eduversity – MERN Stack E-Learning Platform

Eduversity is a full-stack e-learning platform developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js). It provides a digital learning environment where students can access learning resources and communicate with administrators.

The platform includes role-based authentication, course management, separate dashboards, and a chat module for student-admin communication.

## 🚀 Live Demo

**Frontend:**https://learning-frontend-sand.vercel.app/

**GitHub:**https://github.com/hiba-ct/Learning-frontend

## ✨ Key Features

### 👨‍💼 Admin
- Admin login and authentication.
- Admin dashboard.
- Manage learning courses.
- Communicate with students.
- View and reply to student messages.
- Send announcements and broadcast messages.

### 👩‍🎓 Student
- Student registration and login.
- Student dashboard.
- Access available learning content.
- Send messages to administrators.
- Receive replies and announcements.

### 🔐 Authentication
- JWT-based authentication.
- Token-based user authentication.
- Role-based access for Admin and Student.

### 💬 Chat Module
- Student-to-admin messaging.
- Admin replies to student messages.
- Admin broadcast messages.
- Message management.

## 🛠️ Technologies Used

**Frontend**
- React.js
- React Bootstrap
- React Router
- Font Awesome
- Context API

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication

**Tools**
- Git & GitHub
- Postman
- VS Code
- Render
- Vercel

## 🔄 API Integration

REST APIs connect the React frontend with the Node.js and Express backend.

HTTP methods used:

- **GET:** Retrieve courses and user information.
- **POST:** Register, login, and send messages.
- **PUT:** Update existing information.
- **DELETE:** Remove records where supported.

Axios is used for API communication where configured.

## ♻️ Reusable Components

The application uses reusable React components to improve code organization and maintain consistency.

Examples:
- Navbar
- Sidebar
- Dashboard layouts
- Login and registration forms
- Chat components
- Common UI elements

## 🔑 Authentication Flow

1. Users log in with their credentials.
2. The backend validates the credentials.
3. A JWT token is generated.
4. The frontend stores the authentication information using the authentication context.
5. Access is controlled according to the user's role.

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/hiba-ct/Learning-frontend.git
```

### 2. Navigate to the project

```bash
cd Learning-frontend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm start
```

Open the local URL displayed in your terminal.

**Backend repository:** https://learningapp-server.onrender.com/

## 🎯 Project Objective

The main objective of Eduversity is to provide an organized online learning platform with separate access for administrators and students, making course access and communication easier.

## 👩‍💻 Developer

**Semeena Hiba C**

- GitHub:https://github.com/hiba-ct
- LinkedIn:https://www.linkedin.com/in/hibact/
- Portfolio:https://my-portfolio-alpha-lyart-12.vercel.app/

---

*Eduversity – Learn, Connect and Grow.*
