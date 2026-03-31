# Fullstack Todo List

A simple fullstack todo list application built with **React** (frontend) and **Node.js/Express** (backend).

## Project Structure

```
├── backend/        # Express REST API
│   ├── server.js
│   └── package.json
├── frontend/       # React + Vite app
│   ├── src/
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later)

### Install Dependencies

```bash
cd backend && npm install
cd ../frontend && npm install
```

### Run the Application

Start the backend server:

```bash
cd backend
npm start
```

In a separate terminal, start the frontend dev server:

```bash
cd frontend
npm run dev
```

The frontend runs at `http://localhost:3000` and proxies API requests to the backend at `http://localhost:3001`.

## API Endpoints

| Method | Endpoint         | Description       |
| ------ | ---------------- | ----------------- |
| GET    | `/api/todos`     | List all todos    |
| POST   | `/api/todos`     | Create a new todo |
| PUT    | `/api/todos/:id` | Update a todo     |
| DELETE | `/api/todos/:id` | Delete a todo     |
