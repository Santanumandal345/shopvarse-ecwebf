# ShopVerse - Full-Stack E-Commerce Platform

## 🚀 Overview

ShopVerse is a complete full-stack e-commerce platform with user authentication, product management, shopping cart, and payment integration. Built with the MERN stack (MongoDB, Express, React/HTML, Node.js).

## ✨ Features

### Frontend

- **User Authentication** - Sign up, Login, Logout with JWT
- **Product Showcase** - Dynamic product grid with categories
- **Search & Filter** - Real-time product search by name
- **Shopping Cart** - Add, update, remove items with quantity controls
- **Payment Integration** - Stripe, Razorpay, and Cash on Delivery
- **Responsive Design** - Works on all devices (mobile, tablet, desktop)
- **Interactive UI** - Hover effects, modals, toast notifications

### Backend

- **RESTful API** - Clean API structure with proper HTTP methods
- **User Management** - Registration, Login, JWT authentication
- **Product Management** - CRUD operations with filtering, sorting, pagination
- **Cart Management** - Add, update, remove items
- **Order Processing** - Order creation with payment confirmation
- **Payment Gateways** - Stripe and Razorpay integration
- **Secure** - Password hashing, JWT authentication, input validation

## 🛠️ Technology Stack

### Backend

- Node.js & Express.js
- MongoDB & Mongoose
- JSON Web Tokens (JWT)
- Bcrypt.js (Password hashing)
- Stripe API
- Razorpay API
- Express-validator

### Frontend

- HTML5 & CSS3
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Stripe.js
- Razorpay.js

## 📦 Installation

### Prerequisites

- Node.js (v14+)
- MongoDB (local or Atlas)
- Stripe & Razorpay accounts (for payment testing)

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/shopverse.git
cd shopverse/backend

# Install dependencies
npm install

# Create .env file (see .env.example)
# Start MongoDB locally or use MongoDB Atlas

# Run the server
npm run dev
```
