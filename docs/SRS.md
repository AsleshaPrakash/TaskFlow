# TaskFlow

## Software Requirements Specification (SRS)

---

# 1. Introduction

## 1.1 Purpose

TaskFlow is a modern SaaS-based project management and team collaboration platform developed using the MERN Stack (MongoDB, Express.js, React.js, and Node.js). The purpose of this project is to help teams, startups, students, and freelancers efficiently manage projects, collaborate in real time, track progress, and improve productivity through an intuitive and visually appealing interface.

This Software Requirements Specification (SRS) document defines the functional and non-functional requirements of the TaskFlow application. It serves as a blueprint for the development process and ensures that all stakeholders have a clear understanding of the system before implementation begins.

---

## 1.2 Scope

TaskFlow provides an all-in-one workspace where users can create projects, manage tasks, assign work to team members, communicate through real-time chat, monitor project progress, and receive AI-powered productivity insights.

The platform aims to combine project management, collaboration, communication, automation, and analytics into a single web application with a clean, modern, and user-friendly interface.

---

## 1.3 Development Stack

- Frontend: React.js + Vite + Tailwind CSS
- Backend: Node.js + Express.js
- Database: MongoDB Atlas
- Authentication: JWT + Google OAuth
- Real-time Communication: Socket.IO
- File Storage: Cloudinary
- Deployment: Vercel (Frontend) & Render (Backend)

---

## 1.4 Document Version

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | June 2026 | Aslesha | Initial Software Requirements Specification |

---

# 2. Overall Description

## 2.1 Product Perspective

TaskFlow is a cloud-based Software as a Service (SaaS) web application designed to simplify project management and team collaboration. It provides a centralized platform where users can plan projects, assign tasks, track progress, communicate with teammates, and manage workflows efficiently.

The application is designed to be scalable, secure, responsive, and user-friendly, making it suitable for students, freelancers, startups, and small businesses.

---

## 2.2 Product Functions

The major functions of TaskFlow include:

- User Registration and Authentication
- Workspace Creation and Management
- Project Creation and Management
- Task Assignment and Tracking
- Kanban Board
- Calendar View
- Timeline (Gantt) View
- Team Collaboration
- Real-Time Chat
- Notifications and Reminders
- File Sharing
- AI-Powered Task Suggestions
- Dashboard and Analytics
- User Profile Management
- Admin Dashboard

---

## 2.3 User Classes

The application supports the following types of users:

### Super Admin
- Manages the entire platform.
- Monitors users and workspaces.
- Views platform analytics.

### Workspace Owner
- Creates workspaces.
- Invites team members.
- Manages workspace settings.

### Project Manager
- Creates and manages projects.
- Assigns tasks.
- Tracks project progress.

### Team Member
- Completes assigned tasks.
- Collaborates with teammates.
- Uploads files and comments.

### Guest User
- Can view shared projects with limited permissions.

---

## 2.4 Operating Environment

TaskFlow will run on:

- Windows
- macOS
- Linux

Supported Browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

Responsive Devices:

- Desktop
- Laptop
- Tablet
- Mobile Browser

---

## 2.5 Design Constraints

The system will be developed using:

- MERN Stack
- REST APIs
- JWT Authentication
- MongoDB Database
- Socket.IO for Real-Time Communication
- Cloudinary for File Storage

The application should remain responsive, secure, and scalable while maintaining clean and modular code.

---

## 2.6 Assumptions and Dependencies

The system assumes that users have:

- Internet connectivity.
- A modern web browser.
- A valid email address for registration.
- Basic knowledge of using web applications.

The application depends on:

- MongoDB Atlas
- Cloudinary
- Google OAuth
- Vercel
- Render