# Appointy - Doctor Appointment Web App

> **Created by [Shraddha Barage](https://github.com/shraddhab3030)**

Appointy is a full-stack web application designed to make healthcare accessible by simplifying the doctor appointment booking process. Built on the MERN stack, it features role-based access for **Patients**, **Doctors**, and **Admins**, integrated with online payment gateways (Stripe & Razorpay) for secure transactions.

---

## 🛠️ Tech Stack

* **Frontend:** React.js, HTML5, CSS3, JavaScript (ES6+)
* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Authentication:** JSON Web Token (JWT)
* **Payment Gateways:** Razorpay, Stripe

---

## 🔑 Key Features

### 👤 Patient Module
* **Authentication:** Sign up, log in, and manage personal profile (avatar, contact info, address).
* **Booking System:** Search doctors by specialty, select dates/slots, and book appointments.
* **Payments:** Supports Cash on Delivery, Stripe, and Razorpay.
* **Appointment Management:** View upcoming/past bookings, reschedule, or cancel.

### 🩺 Doctor Module
* **Dashboard:** Visual analytics for total earnings, patient count, and upcoming schedules.
* **Profile Control:** Manage availability status, consulting fees, bio, and clinic address.
* **Patient Management:** View appointment details and mark sessions as *Completed* or *Cancelled*.

### 🛡️ Admin Panel
* **Analytics Hub:** System-wide metrics for total doctors, total patients, and overall appointments.
* **Doctor Management:** Add new doctors with qualifications, specialties, fees, and credentials; edit or delete existing profiles.
* **Global Appointments:** Oversee and manage status updates for all system-wide bookings.

---

## 📄 Page Breakdown

* **Home Page:** Dynamic specialty search, featured top doctors, and company info (About, Delivery, Privacy, Contact).
* **All Doctors Page:** Filterable gallery of registered medical professionals.
* **Doctor Detail Page:** Doctor specs, qualifications, fee structure, interactive booking calendar, and related doctor recommendations.
* **User Profile:** Personal information hub with appointment history and status tracking.

---

## 📦 Folder Structure

appointy/
├── client/          # Frontend (React.js)
├── server/          # Backend (Node.js, Express.js)
├── models/          # MongoDB Schemas
├── controllers/     # API Controllers
├── routes/          # API Routes
├── middleware/      # Authentication and Error Handling
├── config/          # Configuration Files
├── utils/           # Utility Functions
├── public/          # Static Files
└── .env             # Environment Variables