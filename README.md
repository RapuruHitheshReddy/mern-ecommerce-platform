<h1 align="center">MERN E-Commerce Platform 🛒</h1>

<p align="center">
A full-stack e-commerce web application built using the MERN stack, featuring secure authentication,
product management, payments, and an admin dashboard.
</p>

---

## 🚀 Project Overview

This project is a **production-ready MERN E-Commerce platform** designed to demonstrate
real-world full-stack development concepts such as authentication, payments, caching,
and scalable backend architecture.

It includes both **user-facing features** and **admin-level controls**, making it suitable
for showcasing full-stack skills in placement interviews.

---

## ✨ Key Features

### 🔐 Authentication & Security
- Secure user authentication using **JWT (Access & Refresh Tokens)**
- Role-based access control (User / Admin)
- Protected routes and API endpoints

### 🛒 E-Commerce Functionality
- Product listing with categories
- Shopping cart management
- Coupon and discount system
- Secure checkout flow

### 💳 Payments
- **Stripe payment gateway** integration
- Order creation and payment verification

### 👑 Admin Dashboard
- Product and category management
- Order tracking
- Sales analytics and insights

### ⚡ Performance & Scalability
- **MongoDB** for data persistence
- **Redis caching** using Upstash
- Optimized API responses

### 🎨 UI & Design
- Responsive UI built with **Tailwind CSS**
- Modern and clean user experience

---

## 🛠️ Tech Stack

**Frontend**
- React
- Tailwind CSS
- Vite

**Backend**
- Node.js
- Express.js
- MongoDB
- Redis (Upstash)

**Other Tools**
- Stripe (Payments)
- Cloudinary (Image storage)
- JWT Authentication

---

## 📁 Environment Variables

Create a `.env` file in the root directory and configure the following:

```env
PORT=5000
MONGO_URI=your_mongo_uri

UPSTASH_REDIS_URL=your_redis_url

ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

### Run this app locally

```shell
npm run build
```

### Start the app

```shell
npm run start
```
