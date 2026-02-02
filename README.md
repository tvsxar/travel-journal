# Travel Journal (Journee)

A personal, full-featured travel blogging platform built with the **MERN stack** (MongoDB, Express.js, React, Node.js).
This project is designed as a private digital diary where users can document their journeys, upload photos, and keep their memories secure in a personal account.

---

## Table of Contents

- [Description](#description)
- [Features](#features)
- [Technologies & Stack Explanation](#technologies--stack-explanation)
- [Architecture & Flow](#architecture--flow)
- [Installation & Run](#installation--run)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Author](#author)

---

## Description

Travel Journal allows you to:

- Personalized Experience: Each user has a private space—you only see and manage your own travel stories.
- Secure Access: Standard email/password registration or fast Google OAuth integration.
- Visual Memories: Upload and manage high-quality travel photos via Cloudinary.
- Full Control: Create, read, update, and delete (CRUD) your travel entries with a rich, responsive UI.

Backend is built with **Node.js + Express.js** and **MongoDB**.  
Frontend is built with **React (Vite)** and styled with **Tailwind CSS**.

---

## Features

- Secure authentication using JWT and Bcrypt for password hashing
- Sign in effortlessly with one click via **Google**
- Seamless image uploads and cloud storage integration using **Cloudinary**
- Backend protection that ensures only the owner can access or modify their specific data
- Responsive design built with Tailwind CSS, optimized for both desktop and mobile "on-the-go" posting.
- **Dockerized** setup for one-command orchestration
- **MERN stack** setup (MongoDB, Express.js, React, Node.js)  

---

## Technologies & Stack Explanation

- **MongoDB** — NoSQL database for storing posts  
- **Mongoose** — ODM for MongoDB  
- **Express.js / Node.js** — backend REST API  
- **React (Vite)** — frontend framework  
- **Tailwind CSS** — utility-first styling  
- **axios** — for HTTP requests from frontend  
- **Cloudinary** — cloud service for image management
- **Docker & Docker Compose** — for containerization and environment orchestration 
- **Google OAuth 2.0** — Social login integration.

---

## Architecture & Flow

1. Authentication: User logs in; the server generates a JWT token.  
2. Authorization: The React frontend attaches the JWT to the header of every API request.
3. Data Filtering: The backend extracts the `userId` from the token to ensure the database only returns entries belonging to that specific user.
4. Media Handling: Photos are streamed to Cloudinary; the resulting URL is stored in the MongoDB document.
5. In development, Docker Volumes ensure instant Hot Reload for both services.

---

## Installation & Run

### 1. The Quickest Way (Docker Compose)

_Requires [Docker](https://www.docker.com/get-started/)_

1. Create a `.env` file inside `backend/` (see variables below)
2. Run everything with one command:
   ```bash
   docker-compose up --build
   ```
3. Open http://localhost:5173 in your browser

### 2. Manual Setup (For Development)

If you want to run the services separately without Docker:

#### Backend

```bash
cd backend
npm install jsonwebtoken dotenv cors mongoose bcryptjs cloudinary cookie-parser express multer streamifier nodemon
# Create .env with PORT, MONGO_URL, CLIENT_URL
npm run dev
```

Backend .env variables:
```bash
PORT=1212
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
NODE_ENV=development
CLIENT_URL=http://localhost:5173
GOOGLE_CLIENT_ID=your_google_id
GOOGLE_CLIENT_SECRET=your_google_secret
CLOUDINARY_CLOUD_NAME=your_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
```

---

#### Frontend

```bash
cd frontend
npm install axios tailwindcss
# Create .env with VITE_API_URL
npm run dev
```

Frontend .env variables:
```bash
VITE_API_URL=http://localhost:1111
```

Frontend will be available at:
http://localhost:5173

---

## Project Structure

```
travel-journal/
├─ backend/
│  ├─ middleware/
│  │  └─ auth.js            # JWT verification middleware
│  ├─ models/
│  │  ├─ User.js            # User schema
│  │  └─ Travel.js          # Travel post schema
│  ├─ routes/
│  │  ├─ auth.js            # Register/Login/Google routes
│  │  └─ journal.js         # Private CRUD routes
│  └─ server.js
├─ frontend/
│  ├─ src/
│  │  ├─ components/        # Navbar, TravelCard, AppRouter, ActionButtons, SwitchAuthLink
│  │  ├─ store/             # slices & index.js
│  │  └─ pages/             # AuthPage, HomePage, TravelInfoPage
```

---

## API Endpoints

| Method | Endpoint          | Description                  |
| ------ | ----------------- | ---------------------------- |
| GET    | /api/travel       | Get all posts                |
| POST   | /api/travel       | Add a new post               |
| PUT    | /api/travel/:id   | Update a post                |
| DELETE | /api/travel/:id   | Delete a  post               |
| GET    | /api/travel/:id   | Get a single post by ID      |

---

## Author

**Taras Poiatsyka**\
[GitHub](https://github.com/tvsxar)
