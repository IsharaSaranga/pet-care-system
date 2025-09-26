# 🐾 Pet Care Management System

**A comprehensive full-stack web application designed to manage all aspects of pet care, from veterinary services to pet adoption and e-commerce. This system provides separate interfaces for pet owners, veterinary professionals, and administrators.**

---

## 🌟 Features

### 🎯 **Three Powerful Portals for Complete Pet Care Management**

---

### 🏠 **Pet Owner Portal**
- 🔐 User Authentication & Profile Management  
- 🐕 Pet Management  
- 📅 Appointment System  
- 🏡 Pet Adoption Platform  
- 🔍 Lost & Found System  
- 🛒 E-commerce Marketplace  
- 🎉 Event Management  
- 🔔 Notification System  

---

### 🩺 **Professional Portal**
- 🔐 Professional Authentication  
- 📋 Appointment Management  
- 📊 Pet Medical Records  
- 📈 Professional Dashboard  

---

### 👨‍💼 **Administrative Portal**
- ⚙️ User & Professional Management  
- 📅 Appointment Oversight  
- 🎉 Event Management  
- 🛍️ Store Management  
- 🏡 Adoption Management  

---

## 🛠️ Technology Stack

### Backend  
- Node.js (Express)  
- MongoDB (Mongoose ODM)  
- JWT Authentication  
- bcrypt for Password Hashing  
- Multer + Cloudinary for Image Uploads  
- Nodemailer for Email  
- Stripe for Payments  

### Frontend (Pet Owner Portal)  
- React + Vite  
- Tailwind CSS  
- React Router  
- Framer Motion (animations)  
- Chart.js (data visualization)  
- Axios (HTTP requests)  
- React Toastify (notifications)  
- jsPDF (PDF generation)  

### Professional Portal  
- React + Vite  
- Tailwind CSS  
- React Router  
- jwt-decode  
- Chart.js  
- jsPDF  

---

## 🗄️ Database Models

- User (owners)  
- Professional (vets, trainers, groomers)  
- Admin  
- Pet  
- Appointment  
- AdoptablePet  
- AdoptionForm  
- Event  
- Product  
- Order  
- LostPet / FoundPet  
- HomeVisit  
- Notification  

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js v16+  
- MongoDB (local or Atlas)  
- Cloudinary account  
- Stripe account  
- Email service (e.g., Gmail, SendGrid)  

### Environment Variables
Create a `.env` in `backend/`:

```env
MONGODB_URI=mongodb://localhost:27017/pet-care-system
JWT_SECRET=your_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
STRIPE_SECRET_KEY=your_stripe_secret
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email
EMAIL_PASS=your_app_password
PORT=5000
