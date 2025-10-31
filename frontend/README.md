# 🧩 Task Manager – Full Stack Project

A simple full-stack **Task Management System** built using **Node.js (Express)**, **SQLite**, and **React + TailwindCSS**.  
It allows users to create, view, update, and filter tasks, with an AI-style "Smart Insights" summary.

---

## ⚙️ Tech Stack

**Backend:** Node.js, Express, better-sqlite3  
**Frontend:** React, Axios, TailwindCSS  
**Database:** SQLite (local file: `task_tracker.db`)

---

## 🧱 Project Structure

TaskManager/
├── backend/
│ ├── src/
│ │ ├── db/db.js
│ │ └── routes/tasks_routes.js
│ ├── server.js
│ └── package.json
│
├── frontend/
│ ├── src/App.jsx
│ ├── tailwind.config.js
│ └── package.json
│
├── README.md
├── DECLARATION.md
└── notes.md

---

## 🚀 How to Run the Project Locally

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Lokesh-Rella/Task-Manager

setup Backend

cd backend
npm install
node server.js
Server runs at → http://localhost:3000

Setup Frontend

cd ../frontend
npm install
npm run dev
Frontend runs at → http://localhost:3001
 
API Endpoints

Method	Endpoint	Description
GET	/tasks	Fetch all tasks (supports filters/sort)
POST	/tasks	Create a new task
PATCH	/tasks/:id	Update a task
GET	/tasks/insight	Get smart insights summary

Features
Create, update, and list tasks

Filter and sort by priority, status, or due date

View “Smart Insights” (auto-generated productivity summary)

Modern Tailwind-based responsive UI

Future Enhancements

Deploy backend (Render) + frontend (Vercel)