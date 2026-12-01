<div align="center">

#  Full-Stack AI-Powered Blog App

**A MERN-stack blogging platform with an admin dashboard and AI-assisted content generation powered by Google Gemini.**

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

<p>
  <a href="#-features">Features</a> ·
  <a href="#-tech-stack">Tech Stack</a> ·
  <a href="#-project-structure">Structure</a> ·
  <a href="#-getting-started">Getting Started</a> ·
  <a href="#-api-reference">API</a> ·
  <a href="#-deployment">Deployment</a>
</p>

</div>

---

## 📖 Overview

This project is a full-stack blog platform split into a **React + Vite client** and an **Express + MongoDB server**. Visitors can browse published posts and leave comments. An admin signs in to a dashboard to write posts, **generate draft content with Google Gemini**, upload cover images through ImageKit, publish or unpublish posts, and moderate comments.

<!--
  Add screenshots here, for example:
  ![Home page](./docs/home.png)
  ![Admin dashboard](./docs/dashboard.png)
-->

## ✨ Features

**Public site**
- Browse all published blog posts with category filtering
- Read individual posts, with AI-generated text rendered from Markdown
- Leave comments on posts (shown after admin approval)
- Newsletter sign-up section and fully responsive layout

**Admin dashboard**
- Secure admin login protected with **JWT**
- Dashboard overview of blogs and comments
- Create posts with a **rich-text editor (Quill)** and cover image upload
- **AI content generation** from a topic prompt using Google Gemini
- Publish or unpublish and delete posts
- Approve or delete reader comments

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React, Vite, Tailwind CSS, React Router, Axios, Quill, Marked, Motion, React Hot Toast |
| **Backend** | Node.js, Express, Mongoose, JWT, Multer, CORS |
| **Database** | MongoDB |
| **AI** | Google Gemini (`@google/genai`) |
| **Media** | ImageKit (image upload and optimization) |
| **Deployment** | Vercel (client and server) |

## 📁 Project Structure

```
Full-Stack-AI-Powered-Blog-App/
├── client/                     # React + Vite frontend
│   └── src/
│       ├── Components/         # Navbar, Header, Blogcard, Bloglist, Newsletter, Footer...
│       │   └── Admin_Components/   # Sidebar, Login, table items
│       ├── Pages/              # HomePage, Blog
│       │   └── Admin/          # Dashboard, AddBlog, Listblog, Comments, Layout
│       └── context/            # AppContext (global state)
└── Server/                     # Express API
    ├── config/                 # MongoDB, Gemini, ImageKit setup
    ├── controllers/            # BlogController, AdminController
    ├── Middlewares/            # JWT auth, Multer upload
    ├── Models/                 # BlogModel, CommentModel
    ├── Routes/                 # blogRoutes, adminRoutes
    └── server.js
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- A [Google Gemini API key](https://aistudio.google.com/)
- An [ImageKit](https://imagekit.io/) account

### 1. Clone the repository
```bash
git clone https://github.com/by-muzammil/Full-Stack-AI-Powered-Blog-App.git
cd Full-Stack-AI-Powered-Blog-App
```

### 2. Configure environment variables

Create a `.env` file in the **project root** (the server reads `../.env` when started from the `Server` folder):

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
Admin_Email=admin@example.com
Admin_Password=your_admin_password
GEMENI_API_KEY=your_gemini_api_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
PORT=3000
```

> **Note:** the Gemini variable is spelled `GEMENI_API_KEY` in the code, so use that exact name.

Create `client/.env`:

```env
VITE_BACKEND_URL=http://localhost:3000
```

### 3. Run the server
```bash
cd Server
npm install
npm run server      # development with nodemon
# or: npm start
```

### 4. Run the client
```bash
cd client
npm install
npm run dev
```

The app is now available at **http://localhost:5173**. Sign in to the admin dashboard with the `Admin_Email` and `Admin_Password` you set above.

## 📡 API Reference

Base URL: `http://localhost:3000`

### Public
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/blog/all` | Get all blog posts |
| `GET` | `/api/blog/:blogId` | Get a single blog post |
| `POST` | `/api/blog/add-comment` | Add a comment to a post |
| `POST` | `/api/blog/comments` | Get the comments for a post |
| `POST` | `/api/admin/login` | Admin login (returns a JWT) |

### Admin (JWT required)
Send the token in the `Authorization` header.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/blog/add` | Create a post (multipart form with `image`) |
| `POST` | `/api/blog/delete` | Delete a post |
| `POST` | `/api/blog/toggle-publish` | Publish or unpublish a post |
| `POST` | `/api/blog/generate` | Generate blog content with Gemini |
| `GET` | `/api/admin/dashboard` | Dashboard data |
| `GET` | `/api/admin/blogs` | All posts, including drafts |
| `GET` | `/api/admin/comments` | All comments |
| `POST` | `/api/admin/approve-comments` | Approve a comment |
| `POST` | `/api/admin/delete-comments` | Delete a comment |

## 🗄️ Data Models

- **Blog:** `title`, `subtitle`, `description`, `category`, `image`, `isPublished`, timestamps
- **Comment:** `blog`, `name`, `content`, `isApproved` (defaults to `false`)

## ☁️ Deployment

Both `client/` and `Server/` include a `vercel.json`, so each can be deployed as its own Vercel project:

1. Deploy `Server/` and add the environment variables above in the Vercel dashboard.
2. Deploy `client/` and set `VITE_BACKEND_URL` to the deployed server URL.

## 👤 Author

**Muzammil Hassan** · [LinkedIn](https://www.linkedin.com/in/muzammil-hassan-557196453/) · [muzammilhassan20012@gmail.com](mailto:muzammilhassan20012@gmail.com)
