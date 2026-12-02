# 🥗 Veg & Fruits E-commerce - MERN Stack

A MERN stack application for buying fresh vegetables and fruits built with React.js, Node.js, Express.js, and MongoDB.

---

## 🚀 Key Features

- **Product Catalog:** Handles product listings with pagination, search, sorting (Price High-Low), and category-based filtering.
- **Payload Optimization:** Structured JSON responses to keep API payloads clean and lightweight.
- **Secure Authentication:** JWT-based user authentication with role-based access control (RBAC).
- **Responsive UI:** Responsive frontend built with React.js and CSS.

---

## 🛠️ Tech Stack

- **Frontend:** React.js, CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Atlas)
- **Cloud/Deployment:** Render, Vercel
- **Tools:** Git, Postman, JWT

---

## 🏗️ Backend Architecture

1. Client sends a request (such as fetching products with pagination, search, or sorting) to the Express API.
2. Controllers query **MongoDB** directly via Mongoose models (`Product`).
3. Admin routes handle creating, updating, and deleting products directly in the database.

---

## 🔧 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/veg-fruits-mern.git](https://github.com/yourusername/veg-fruits-mern.git)
