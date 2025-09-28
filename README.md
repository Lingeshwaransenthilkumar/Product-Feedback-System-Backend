# Product Feedback System - Backend

This is the **backend** of the Product Feedback System, built with **Node.js**, **Express**, and **MongoDB**.
It provides REST API endpoints for authentication, feedback management, upvotes, comments, and replies.
Deployed on **Replit**.

## 🚀 Live API

[Backend Hosted on Replit](https://eaf99e64-d74c-4a8c-90f4-7702d29aab05-00-3o2c69s5159ud.sisko.replit.dev/api)

---

## ⚡ Features

* User authentication (Register/Login with JWT)
* Role-based actions (Admin/User)
* Feedback CRUD operations
* Upvote/Downvote system
* Commenting & replying support

---

## 🛠️ Tech Stack

* **Node.js**
* **Express.js**
* **MongoDB + Mongoose**
* **Replit** for deployment

---

## 📦 Installation & Run Locally

```bash
# Clone repo
git clone https://github.com/Lingeshwaransenthilkumar/Product-Feedback-System-Backend.git
cd backend

# Install dependencies
npm install

# Run server
npm start
```

---

## ⚙️ Environment Variables

Create a `.env` file inside the backend project:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
TOKEN_EXPIRY=3600s
PORT=5000
```

---

## 📡 API Endpoints

### 🔐 Auth Routes

* **POST** `${API_URL}/auth/register` → Register new user
* **POST** `${API_URL}/auth/login` → Login user

### 📝 Feedback Routes

* **GET** `${API_URL}/feedbacks` → Get all feedbacks
* **GET** `${API_URL}/feedbacks/:id` → Get single feedback
* **POST** `${API_URL}/feedbacks` → Create new feedback
* **PATCH** `${API_URL}/feedbacks/:id/upvote` → Upvote/Remove upvote
* **PATCH** `${API_URL}/feedbacks/:id/status` → Update feedback status (Admin only)

### 💬 Comment Routes

* **POST** `${API_URL}/feedbacks/:id/comment` → Add a new comment
* **POST** `${API_URL}/feedbacks/:id/comment/:commentId/reply` → Add a reply to a comment

### 👥 User Routes

* **GET** `${API_URL}/users/count` → Get total number of users

---

## 📂 Project Structure

```
backend/
│── models/
│   ├── User.js
│   ├── Admin.js
│   ├── Feedback.js
│
│── routes/
│   ├── authRoutes.js
│   ├── feedbackRoutes.js
│
│── middleware/
│   ├── authMiddleware.js
│
│── server.js
│── package.json
│── .env
```

---

## 🚀 Deployment

Backend is deployed on **Replit**.
Frontend (React) is deployed on **Vercel** and consumes these APIs.
