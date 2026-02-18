# 🔐 SecureTrack Dashboard

A full-stack cybersecurity dashboard that helps users monitor, analyze, and improve their personal security posture.

Built with **React**, **NestJS**, and **Supabase**.

---

## 🚀 Features

- 🔐 Secure Authentication (Supabase Auth + JWT)
- 🧠 Password Strength Analyzer
- 📊 Security Risk Score System
- 🕵️ Login Activity Monitoring
- 📈 Security Analytics Dashboard
- 🔒 Encrypted Data Handling
- 🛡 Role-Based Access Control (RBAC)

---

## 🏗 Tech Stack

### Frontend
- React
- TailwindCSS / MUI

### Backend
- NestJS
- TypeScript
- JWT Authentication
- bcrypt (Password hashing)

### Database & Auth
- Supabase (PostgreSQL)
- Row Level Security (RLS)

---

## 📂 Project Structure

securetrack-dashboard/
│
├── frontend/ # React application
├── backend/ # NestJS API
├── README.md


---

## 🧠 System Architecture

User → React Frontend → NestJS API → Supabase Database

Authentication Flow:
1. User logs in via Supabase
2. JWT issued
3. Backend validates token
4. Access granted to protected routes

---

## 🔐 Security Features

- Password hashing using bcrypt
- JWT-based authentication
- Secure API validation
- Login activity tracking
- Risk score algorithm
- Role-based authorization

---

## 📊 Future Improvements

- Two-Factor Authentication (2FA)
- Phishing Simulation Module
- Breach Detection API Integration
- Real-time threat alerts
- Admin analytics panel

---

## ⚙️ Installation Guide

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/securetrack-dashboard.git

