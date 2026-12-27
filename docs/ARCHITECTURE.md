# TaskFlow Pro — Architecture

## 1. Create Task Request Flow

```text
React form (Browser)
  │
  │  POST /api/tasks + JWT
  ▼
Express API
  │
  │  1. CORS middleware
  │  2. Auth middleware — verify JWT
  │  3. Validation middleware — check required fields
  │
  ├──► Flask ML service: POST /predict
  │       Input:  days_left, est_hours, category, title, description
  │       Output: priority = High / Medium / Low
  │
  │       If Flask times out or fails:
  │       └──► Express uses a simple rule-based priority fallback
  │
  │  4. INSERT task + priority into PostgreSQL
  │  5. Return 201 Created with the saved task
  ▼
React displays the task with its priority badge
```

**Important:** The browser never talks directly to PostgreSQL or Flask.  
The browser only talks to Express. Express talks to PostgreSQL and Flask.

---

## 2. Stack and Why

- **React (Vite)** — builds the interactive single-page frontend with fast local development.
- **Tailwind CSS** — utility-first styling for quickly building a clean responsive UI.
- **React Router** — handles client-side routes such as login, signup, dashboard, and protected pages.
- **Node.js** — JavaScript runtime for the backend server.
- **Express** — minimal Node.js framework for building the REST API and middleware pipeline.
- **PostgreSQL** — relational database for storing users and tasks with constraints and transactions.
- **JWT** — stateless token-based authentication between React and Express.
- **bcrypt** — hashes passwords before storing them in the database.
- **Python** — language for the machine learning service.
- **pandas** — creates, cleans, and prepares the task-priority dataset.
- **scikit-learn** — trains and evaluates the task-priority classification model.
- **Flask** — lightweight Python web framework exposing the `POST /predict` endpoint.
- **Docker (local)** — runs frontend, backend, ML service, and PostgreSQL consistently on my machine.
- **Vercel (frontend)** — hosts the React frontend.
- **Render (backend + PostgreSQL + ML)** — hosts the Express API, managed PostgreSQL database, and Flask ML service.

---

## 3. Database Tables (Columns Only)

### `users`

- `id`
- `name`
- `email`
- `password_hash`
- `created_at`

### `tasks`

- `id`
- `user_id`
- `title`
- `description`
- `due_date`
- `estimated_hours`
- `category`
- `priority`
- `status`
- `created_at`

---

## 4. Deployment Split

- **Vercel** → React frontend
- **Render** → Express API, PostgreSQL, Flask ML service
