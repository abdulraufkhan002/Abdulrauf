# Inkwell Editorial — Production-Ready MERN Blog Platform

A full-stack, production-ready blog publishing platform built with **Node.js**, **Express.js**, **MongoDB (Mongoose)**, and **React.js (Vite)**.

## Features

- **JWT Authentication & Security**: User registration and login with `bcryptjs` password hashing, signed JWT Bearer tokens, `helmet` HTTP headers, strict `cors`, and endpoint rate limiting.
- **Role-Based Access Control (RBAC)**:
  - **User**: Register, login, create/edit/delete their own articles, and manage drafts/published posts from their personal dashboard.
  - **Admin**: Full access to manage all articles across authors, view platform statistics, promote/demote user roles, and remove users.
- **SEO-Friendly Slug Routing**: Automatic lowercase slug generation from titles (`/blog/my-first-post`) with deterministic duplicate resolution (`-2`, `-3`, etc.).
- **Input Validation & Sanitization**: Schema-based request validation with `express-validator` and stored XSS protection using `sanitize-html`.
- **Consistent REST API**: Standardized JSON responses (`{ success, message, data, meta }`), server-side pagination, search, tag filtering, and centralized Mongoose/JWT error handling.
- **Modern React Frontend**:
  - Axios instance with automatic JWT request interceptor and 401 session cleanup.
  - Dynamic page titles and Open Graph / description meta tags per route and article.
  - Role-protected routes, author dashboard, live HTML preview editor, and Admin Control Center.

## Project Structure

```text
.
├── .gitignore
├── README.md
├── server/
│   ├── config/          # Environment and MongoDB connection
│   ├── controllers/     # HTTP request handlers
│   ├── middleware/      # Auth, RBAC, validation, rate limiting, error handler
│   ├── models/          # Mongoose schemas (User, Post)
│   ├── routes/          # Express route definitions
│   ├── services/        # Business logic layer
│   ├── utils/           # Slugify, HTML sanitizer, error classes, seed script
│   ├── app.js           # Express app setup
│   ├── server.js        # Server bootstrap & graceful shutdown
│   └── .env.example
└── client/
    ├── src/
    │   ├── components/  # Reusable UI components
    │   ├── context/     # AuthContext provider
    │   ├── hooks/       # Custom hooks (useAuth, useDebounce, useDocumentMeta)
    │   ├── pages/       # Route views (Home, PostDetail, Dashboard, Admin, etc.)
    │   └── services/    # Axios instance and API clients
    ├── index.html
    ├── vite.config.js
    └── .env.example
```

## Setup & Installation

### Prerequisites

- Node.js v18+ (tested on Node.js v24)
- MongoDB running locally (`mongodb://127.0.0.1:27017`) or a MongoDB Atlas connection URI

### 1. Configure & Start the Backend

```bash
cd server
cp .env.example .env
npm install
```

Update `server/.env` with your MongoDB URI and a strong `JWT_SECRET`.

Seed the database with an admin account, sample author, and sample articles:

```bash
npm run seed
```

Default seeded credentials (override via `.env`):
- **Admin**: `admin@blogplatform.dev` / `AdminPassword123!`
- **Writer**: `writer@blogplatform.dev` / `WriterPassword123!`

Start the Express server:

```bash
npm run dev
```

The API listens on `http://localhost:5000/api`.

### 2. Configure & Start the Frontend

```bash
cd client
cp .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### 3. Production Build

```bash
cd client
npm run build
```

## REST API Overview

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Health check |
| `POST` | `/api/auth/register` | Public | Register a new user |
| `POST` | `/api/auth/login` | Public | Authenticate & receive JWT |
| `GET` | `/api/auth/me` | Protected | Current user profile |
| `GET` | `/api/posts` | Public | List published posts (paginated, search, tag) |
| `GET` | `/api/posts/:slug` | Public / Optional Auth | Get post by SEO slug |
| `GET` | `/api/posts/me` | Protected | List authenticated user's posts |
| `GET` | `/api/posts/manage/:id` | Owner / Admin | Fetch post by ID for editing |
| `POST` | `/api/posts` | Protected | Create a new post |
| `PUT` | `/api/posts/:id` | Owner / Admin | Update an existing post |
| `DELETE` | `/api/posts/:id` | Owner / Admin | Delete a post |
| `GET` | `/api/admin/stats` | Admin | Platform counts |
| `GET` | `/api/admin/posts` | Admin | List all posts (all authors & drafts) |
| `GET` | `/api/admin/users` | Admin | List all registered users |
| `PATCH` | `/api/admin/users/:id/role` | Admin | Update a user's role |
| `DELETE` | `/api/admin/users/:id` | Admin | Delete user and their posts |
