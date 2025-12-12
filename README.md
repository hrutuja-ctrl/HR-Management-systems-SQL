📌 Employee Management System

A simple and efficient Employee Management System built using Node.js, Express.js, MongoDB, HTML, CSS, and JavaScript.
This system allows easy management of employees, departments, and salary details with a clean, user-friendly interface.

🚀 Features

Login & Authentication

Add / Edit / Delete Employees

Department Management

Salary & Role Tracking

Manage Employee Records

Dashboard Overview

Search, Sort & Filter Options

Responsive UI

🛠 Tech Stack

Frontend: HTML, CSS, JavaScript

Backend: Node.js, Express.js

Database: MongoDB

Templating: EJS

Tools: VS Code, Postman, MongoDB Compass

📁 Folder Structure

├── public/               # CSS, JS, Images

├── routes/               # Route handlers

├── models/               # MongoDB schemas

├── views/                # EJS templates

├── controllers/          # Application logic

├── app.js                # Main server file

└── package.json

⚙️ Installation & Setup
1️⃣ Clone the repository

git clone https://github.com/<your-username>/<repo-name>.git

2️⃣ Install dependencies

npm install

3️⃣ Setup Environment Variables-Create a .env file in the root:

MONGO_URI=your-mongodb-url
PORT=5000
JWT_SECRET=yourSecretKey

4️⃣ Start the server
npm start


Server will run at:
👉 http://localhost:5000

🧩 Database Schema
Employee Schema

Full Name

Email

Phone

Department

Salary

Joining Date

Role

Department Schema

Department Name

Description

🚀 Future Enhancements

Role-based Access (Admin, HR)

Attendance Management

Payroll Automation

Analytics & Charts

API for Mobile App Integration

