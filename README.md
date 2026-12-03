<div align="center">

# 🎓 Uni Insight – University News & Events Platform

**Centralized university platform that keeps students, faculty, staff, and visitors informed with the latest campus news, events, and updates.**

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Grade](https://img.shields.io/badge/Graduation_Project-Grade_A+-2EA44F?style=flat)

</div>

---

## 📖 Overview

Uni Insight is the graduation project of a student team at the Faculty of Computers and Information, Menofia University, graded **A+ (Excellent)**. It gives the university one central place for news and events, made up of two applications:

- **Public website:** where students, staff, and visitors browse news, events, and university information.
- **Admin dashboard:** where authorized staff publish and manage all content.

## 🚀 Features

### 🌐 Public Website

- **News and events** with a news archive
- **University information:** leadership, faculties, departments, and other universities
- **Media gallery** for photos from campus activities
- **Newsletter subscription** for the latest updates

### 🛠️ Admin Dashboard

- **Content management** for news, sector news, newcomer news, events, and the gallery
- **University data management** for faculties, departments, staff, and leadership
- **Admin accounts with permissions** to control who can manage each section
- **Secure authentication** with JWT, hashed passwords, token blacklisting on logout, and password reset by email

## 🧰 Tech Stack

| Category | Technologies |
| --- | --- |
| Backend | NestJS, TypeScript, TypeORM |
| Database | MySQL |
| Frontend | React 18, React Router, PrimeReact, Material UI, Bootstrap |
| Security | JWT, bcrypt |
| Integrations | Nodemailer |

## 📁 Project Structure

```
├── website
│   ├── LastBackEnd   # NestJS API for the public website
│   └── WebSite       # React public website
└── dashboard
    ├── LastBackEnd   # NestJS API for the admin dashboard
    └── FrontEndus    # React admin dashboard
```

## ✅ Prerequisites

- Node.js 18+ and npm
- MySQL 8

## ⚡ Getting Started

1. **Clone the repository**

```bash
git clone https://github.com/ayaHathout/Uni-Insight-University-Portal.git
cd Uni-Insight-University-Portal
```

2. **Set up the database** — create a MySQL database named `final_graduation_project_db` and update the connection settings in each backend's `src/app.module.ts`.

3. **Run a backend** (repeat for `website/LastBackEnd` and `dashboard/LastBackEnd`)

```bash
cd dashboard/LastBackEnd
npm install
npm run start:dev
```

4. **Run a frontend** (repeat for `website/WebSite` and `dashboard/FrontEndus`)

```bash
cd dashboard/FrontEndus
npm install
npm start
```

## 👥 Contributors

- **[Aya Hathout](https://github.com/ayaHathout)**
- **[Alaa Hathout](https://github.com/AlaaHathout)**
- **[Esraa Elnajjar](https://github.com/EsraaElnajjar)**
- **[Esraa Hussein](https://github.com/esraa733)**
- **[Esraa Ahmed](https://github.com/EsraaAhmedAli)**

Feel free to reach out for questions, collaboration, or feedback.
