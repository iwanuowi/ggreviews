# 🎮 GGReviews: Game Review Platform

A full-stack web platform where gamers post reviews, upload images and discuss games through comments. Built with React on the front end and a Node.js + Express API backed by MongoDB.

<!-- SCREENSHOTS: upload images to the repo (e.g. a "screenshots" folder) and replace the lines below -->
<!--
<p align="center">
  <img src="screenshots/games.png" width="45%" alt="Games page" />
  <img src="screenshots/review.png" width="45%" alt="Review page" />
</p>
-->

## ✨ Features

- **Accounts:** register and log in with secure, hashed passwords and JWT authentication
- **Games:** browse games, filter by genre, and add, edit or manage game entries
- **Reviews:** post, edit and delete reviews with image uploads
- **Comments:** reply to reviews and edit your comments
- **Feedback:** send feedback through a dedicated page
- **Responsive UI:** built with React and Material UI, with toast notifications and animations

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, React Router, Material UI, Axios |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth & uploads | JWT, bcrypt, Multer |

## 📁 Project Structure

```
ggreviews/
├── client/   # React front end (Vite)
│   └── src/
│       ├── pages/       # Games, reviews, comments, auth, admin pages
│       ├── components/
│       └── utils/       # API helpers
└── server/   # Express REST API
    ├── controllers/
    ├── models/          # User, Game, Genre, Review, Comment, Feedback
    ├── routes/
    └── middleware/      # JWT auth
```

## 🚀 Running Locally

**Requirements:** Node.js and a MongoDB database (local, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)

1. Clone the repository:
   ```bash
   git clone https://github.com/iwanuowi/ggreviews.git
   cd ggreviews
   ```
2. Set up and start the **backend**:
   ```bash
   cd server
   npm install
   ```
   Create a `.env` file in `server/`:
   ```env
   MONGODB_URL=mongodb://localhost:27017
   JWT_SECRET=your_secret_key
   ```
   Then start the server (it runs on port 8888):
   ```bash
   npx nodemon server.js
   ```
3. In a new terminal, start the **frontend**:
   ```bash
   cd client
   npm install
   npm run dev
   ```
4. Open the URL Vite shows (usually `http://localhost:5173`).

## 🔌 API Overview

| Endpoint | Purpose |
|---|---|
| `/api/users` | Register and log in |
| `/api/games` | Game CRUD |
| `/api/games/:gameId/reviews` | Reviews for a game |
| `/api/reviews` | Review management |
| `/api/comments` | Comments on reviews |
| `/api/genres` | Game genres |
| `/api/feedbacks` | User feedback |

## 📚 What I Learned

- Building a REST API with Express and modelling related data in MongoDB
- Implementing JWT authentication and password hashing
- Handling image uploads end to end
- Building a responsive, multi-page React app that consumes an API

## 👤 Author

**Ivan Owi**: [GitHub](https://github.com/iwanuowi) · [LinkedIn](https://www.linkedin.com/in/ivan-owi-212909343/)
