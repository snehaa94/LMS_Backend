# 📚 Learning Management System (LMS) – Backend

This is the **backend service** for a full-featured Learning Management System (LMS), built with **Node.js, Express.js, MongoDB, and TypeScript**.  
It provides REST APIs for **user authentication, course management, payments, notifications, and analytics**.  

---

## 🚀 Features

- **Authentication & Authorization**
  - JWT-based authentication
  - Role-based access control (Admin, Instructor, Student)

- **User Management**
  - Registration, login, logout
  - Profile update & password management
  - Social authentication (Google/Facebook)

- **Course Management**
  - Create, edit, delete courses (Admin/Instructor only)
  - Upload course content & video integration (VdoCipher)
  - Course reviews, Q&A, and replies

- **Payments**
  - Stripe integration for secure payments
  - Order creation & tracking

- **Notifications**
  - Real-time notifications using **Socket.IO**
  - Admin-controlled notification updates

- **Analytics**
  - User, course, and order statistics
  - MongoDB aggregation for dashboard insights

- **Other Integrations**
  - Cloudinary (media storage)
  - Nodemailer (email service)
  - Redis (caching with ioredis)
  - Cron jobs for scheduled tasks

---

## 🛠️ Tech Stack

- **Backend Framework:** Node.js, Express.js, TypeScript  
- **Database:** MongoDB, Redis  
- **Authentication:** JWT, Cookie-based sessions  
- **Payments:** Stripe  
- **Media Storage:** Cloudinary  
- **Real-time Communication:** Socket.IO  
- **Others:** Nodemailer, Cron jobs, Axios, EJS  

---

## ⚡ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/snehaa94/LMS_Backend.git
   cd LMS_Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup environment variables**
   Create a `.env` file in the root directory:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   STRIPE_SECRET_KEY=your_stripe_secret
   STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
   CLOUDINARY_CLOUD_NAME=your_cloudinary_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_secret
   REDIS_URL=your_redis_url
   EMAIL_HOST=smtp.example.com
   EMAIL_USER=your_email@example.com
   EMAIL_PASS=your_email_password
   ```

4. **Run the server (development mode)**
   ```bash
   npm run dev
   ```

5. **Build and run (production)**
   ```bash
   npm run build
   npm start
   ```

---

## 📡 API Endpoints

### 🔑 User Routes
- `POST /api/user/registration` – Register user  
- `POST /api/user/login` – Login user  
- `GET /api/user/logout` – Logout user  
- `GET /api/user/me` – Get user profile  
- `PUT /api/user/update-user-info` – Update profile  
- `PUT /api/user/update-user-password` – Update password  
- `PUT /api/user/update-user-avatar` – Update profile picture  

### 🎓 Course Routes
- `POST /api/course/create-course` – Create course (Admin)  
- `PUT /api/course/edit-course/:id` – Edit course  
- `GET /api/course/get-course/:id` – Get single course  
- `GET /api/course/get-courses` – Get all courses  
- `DELETE /api/course/delete-course/:id` – Delete course (Admin)  

### 💳 Order & Payment Routes
- `POST /api/order/create-order` – Create new order  
- `GET /api/order/get-orders` – Get all orders (Admin)  
- `POST /api/order/payment` – Process payment  

### 🔔 Notification Routes
- `GET /api/notification/get-all-notifications` – Get notifications (Admin)  
- `PUT /api/notification/update-notification/:id` – Update notification  

### 📊 Analytics Routes
- `GET /api/analytics/get-users-analytics` – User stats  
- `GET /api/analytics/get-orders-analytics` – Order stats  
- `GET /api/analytics/get-courses-analytics` – Course stats  

---

## 🤝 Contribution

1. Fork the repo  
2. Create a new branch (`feature/my-feature`)  
3. Commit your changes (`git commit -m "Added new feature"`)  
4. Push to branch (`git push origin feature/my-feature`)  
5. Open a Pull Request  

---

## 📜 License

This project is licensed under the **MIT License**.  

---

## 👩‍💻 Author

**Sneha Kashyap**  
- [LinkedIn](https://www.linkedin.com/in/sneha-kashyap-676965265/)  
- [GitHub](https://github.com/snehaa94)  
