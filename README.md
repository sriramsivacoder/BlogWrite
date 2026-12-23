# BlogWrite

A full-stack blogging platform to write, publish, and share your insights.

BlogWrite is structured as a monorepo containing a **React + Vite** frontend and a **Node.js + Express + MongoDB** REST API backend.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [API Reference](#api-reference)
- [Frontend Routes](#frontend-routes)
- [License](#license)

---

## Features

- **User Authentication:** Register and log in securely using `bcryptjs` password hashing and JSON Web Tokens (JWT).
- **Protected Routes & Dashboard:** Authenticated users can access a personal dashboard to manage their posts.
- **Full Blog CRUD:** Create, read, update, and delete blog posts persisted in MongoDB.
- **Responsive UI & Animations:** Built with Material UI (`@mui/material`), Framer Motion, and `react-hot-toast` notifications.
- **Automatic Auth Handling:** Axios request/response interceptors attach Bearer tokens and redirect to `/login` on `401 Unauthorized` responses.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Material UI (MUI), Emotion, React Router v7, Axios, Framer Motion, React Hot Toast, `jwt-decode` |
| **Backend** | Node.js, Express 5, Mongoose 9 (MongoDB), `jsonwebtoken`, `bcryptjs`, `cors`, `dotenv` |
| **Tooling** | ESLint, Nodemon |

---

## Project Structure

```text
blog_website/
├── backend/
│   ├── config/
│   │   └── db.js               # MongoDB connection (uses DB_URL)
│   ├── controller/
│   │   ├── authController.js   # Register & login handlers
│   │   └── blogController.js   # Blog CRUD handlers
│   ├── middleware/
│   │   └── authMiddleware.js   # JWT verification middleware
│   ├── models/
│   │   ├── User.js             # User schema (name, email, password)
│   │   └── blogScheme.js       # Blog schema (title, content, author)
│   ├── routes/
│   │   ├── authRoutes.js       # /api/auth routes
│   │   └── blogRoutes.js       # /api/blogs routes
│   ├── package.json
│   └── server.js               # Express app entry point
├── frontend/
│   ├── public/                 # Static assets
│   ├── src/
│   │   ├── api/
│   │   │   └── axios.js        # Axios instance & auth interceptors
│   │   ├── components/         # Navbar, BlogCard, Loader, EmptyState, ProtectedRoute
│   │   ├── context/
│   │   │   └── AuthContext.jsx # Global auth state
│   │   ├── layouts/
│   │   │   └── MainLayout.jsx
│   │   ├── pages/              # Home, Login, Register, Dashboard, CreateBlog, EditBlog, ViewBlog, NotFound
│   │   ├── styles/
│   │   ├── App.jsx             # Application router
│   │   └── main.jsx
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── LICENSE
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18 or later recommended)
- **npm**
- **MongoDB** (local instance or MongoDB Atlas connection string)

### Backend Setup

1. Navigate to the backend directory and install dependencies:

   ```bash
   cd backend
   npm install
   ```

2. Create a `.env` file in `backend/` with the following variables:

   ```env
   DB_URL=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   PORT=10000
   ```

   > **Note:** `PORT` is optional and defaults to `10000` if omitted.

3. Start the backend development server:

   ```bash
   npm run dev
   ```

### Frontend Setup

1. Open a new terminal, navigate to the frontend directory, and install dependencies:

   ```bash
   cd frontend
   npm install
   ```

2. *(Optional)* If you want the frontend to point to your local backend instead of the deployed API, update `baseURL` in `frontend/src/api/axios.js` (e.g., `http://localhost:10000/api`).

3. Start the Vite development server:

   ```bash
   npm run dev
   ```

4. Other available frontend scripts:

   ```bash
   npm run build    # Production build
   npm run preview  # Preview production build locally
   npm run lint     # Run ESLint
   ```

---

## API Reference

### Authentication (`/api/auth`)

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | No | Register a new user (`name`, `email`, `password`) |
| `POST` | `/api/auth/login` | No | Authenticate user and return JWT |

### Blogs (`/api/blogs`)

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/blogs` | No | Retrieve all blog posts |
| `GET` | `/api/blogs/:id` | No | Retrieve a single blog post by ID |
| `POST` | `/api/blogs` | Yes (`Bearer`) | Create a new blog post |
| `PUT` | `/api/blogs/:id` | Yes (`Bearer`) | Update an existing blog post |
| `DELETE` | `/api/blogs/:id` | Yes (`Bearer`) | Delete a blog post |

---

## Frontend Routes

| Path | Access | Description |
| :--- | :--- | :--- |
| `/` | Public | Home page displaying blog posts |
| `/login` | Public | User login page |
| `/register` | Public | User registration page |
| `/blog/:id` | Public | Full blog post view |
| `/dashboard` | Protected | User dashboard for managing blogs |
| `/create` | Protected | Create a new blog post |
| `/edit/:id` | Protected | Edit an existing blog post |
| `*` | Public | 404 Not Found page |

---

## License

See the [LICENSE](./LICENSE) file for details.
