# 📋 Team Task Manager (TaskFlow)

A full-stack MERN application for managing team projects and tasks with role-based access control.

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (or local MongoDB)

### Backend Setup

```bash
cd backend
npm install
```

Update `.env` with your MongoDB URI and JWT secret:
```
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/taskmanager
JWT_SECRET=your_super_secret_key
```

```bash
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## 🔧 Local single-service deploy (serve built frontend from backend)

These steps build the frontend and serve the static `dist` from the backend Express server. Useful for testing the production bundle locally.

1. Ensure Node.js v18+ is installed.
2. From the repo root, install backend and frontend dependencies:

```bash
cd backend
npm install
cd ../frontend
npm install
```

3. Create a `.env` in `backend` (you can copy from `.env.example`):

```text
MONGO_URI=your_mongo_uri
JWT_SECRET=some_secret
CLIENT_URL=http://localhost:5173
PORT=5000
```

4. Build the frontend and start the backend:

```bash
cd frontend
npm run build
cd ../backend
npm start
```

5. Open http://localhost:5000 — the backend will serve the frontend if the `dist` folder exists.

If you prefer development mode with Vite hot reload, run the frontend dev server instead:

```bash
cd frontend
npm run dev
```


## 🔐 Roles

| Role   | Permissions |
|--------|-------------|
| Admin  | Create/edit/delete projects & tasks, assign members |
| Member | View projects they belong to, update status of their tasks |

## 📁 Tech Stack

- **Frontend**: React, Vite, Tailwind CSS, React Router, Axios
- **Backend**: Node.js, Express, MongoDB, Mongoose, JWT
