# 🚀 GetPlaced — Full-Stack Job Portal

<div align="center">

![GetPlaced Banner](https://img.shields.io/badge/GetPlaced-Job%20Portal-6C63FF?style=for-the-badge&logo=briefcase&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Frontend-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**A modern, full-stack job portal that connects students with top recruiters.**

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the App](#running-the-app)
- [API Endpoints](#-api-endpoints)
- [Database Models](#-database-models)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 About the Project

**GetPlaced** is a fully functional job portal web application built with the MERN stack (MongoDB, Express, React, Node.js). It provides a seamless experience for two types of users:

- **Students** — Browse jobs, apply with a resume, manage their profile, and track application statuses.
- **Recruiters** — Register companies, post job listings, and review/manage applications from candidates.

---

## ✨ Features

### 👨‍🎓 For Students
- 🔐 **Authentication** — Secure Sign Up & Login with JWT tokens stored in cookies
- 📄 **Profile Management** — Upload profile photo and resume (via Cloudinary), add bio & skills
- 🔍 **Job Search & Browse** — Filter jobs by role, location, and job type
- 📬 **Apply for Jobs** — One-click apply with uploaded resume
- 📊 **Track Applications** — View all applied jobs and their current statuses

### 🏢 For Recruiters
- 🏭 **Company Management** — Register and update company profiles with logo uploads
- 📝 **Post Jobs** — Create job listings with detailed requirements, salary, and position count
- 👥 **Manage Applicants** — View applicant list for each job and update application status (Accepted / Rejected)
- 🛡️ **Protected Routes** — Recruiter-only access to the admin dashboard

### 🔧 General
- 🌙 **Dark Mode Support** — Theme toggling powered by `next-themes`
- ⚡ **Optimistic UI** — Fast, reactive UX with Redux Toolkit for global state
- 🎞️ **Smooth Animations** — Framer Motion animations throughout the app
- 🗂️ **Category Carousel** — Quick job category filtering from the home page

---

## 🧰 Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| React 18 | UI Framework |
| Vite | Build Tool & Dev Server |
| React Router DOM v6 | Client-side Routing |
| Redux Toolkit + Redux Persist | Global State Management |
| Axios | HTTP Client |
| Tailwind CSS | Utility-first Styling |
| Radix UI | Accessible UI Primitives |
| Framer Motion | Animations |
| Lucide React | Icon Library |
| Sonner | Toast Notifications |

### Backend
| Technology | Purpose |
|------------|---------|
| Node.js + Express | REST API Server |
| MongoDB + Mongoose | Database & ODM |
| JSON Web Tokens (JWT) | Authentication |
| bcryptjs | Password Hashing |
| Cloudinary | Image & Resume Storage |
| Multer | File Upload Middleware |
| Cookie Parser | JWT Cookie Handling |
| dotenv | Environment Configuration |
| nodemon | Development Auto-restart |

---

## 📁 Project Structure

```
jobportal-GetPlaced/
├── backend/                    # Node.js + Express REST API
│   ├── controllers/            # Route handler logic
│   │   ├── user.controller.js
│   │   ├── company.controller.js
│   │   ├── job.controller.js
│   │   └── application.controller.js
│   ├── models/                 # Mongoose data schemas
│   │   ├── user.model.js
│   │   ├── company.model.js
│   │   ├── job.model.js
│   │   └── application.model.js
│   ├── routes/                 # Express route definitions
│   │   ├── user.route.js
│   │   ├── company.route.js
│   │   ├── job.route.js
│   │   └── application.route.js
│   ├── middlewares/            # Auth & file upload middlewares
│   ├── utils/                  # DB connection & Cloudinary helpers
│   ├── .env                    # Backend environment variables
│   ├── index.js                # Server entry point
│   └── package.json
│
└── frontend/                   # React + Vite SPA
    ├── src/
    │   ├── components/
    │   │   ├── auth/           # Login & Signup pages
    │   │   ├── admin/          # Recruiter dashboard (Companies, Jobs, Applicants)
    │   │   ├── shared/         # Navbar, Footer
    │   │   └── ui/             # Reusable UI components (Button, Dialog, etc.)
    │   ├── hooks/              # Custom React hooks (data fetching)
    │   ├── redux/              # Redux store, slices (auth, job, company, application)
    │   ├── utils/              # Axios instance & API constants
    │   ├── App.jsx             # App router setup
    │   └── main.jsx            # React entry point
    ├── index.html
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [MongoDB](https://www.mongodb.com/) (local instance or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- A free [Cloudinary](https://cloudinary.com/) account

---

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/30Chetan/jobportal-GetPlaced.git
cd jobportal-GetPlaced
```

**2. Install Backend Dependencies**
```bash
cd backend
npm install
```

**3. Install Frontend Dependencies**
```bash
cd ../frontend
npm install
```

---

### Environment Variables

Create a `.env` file inside the `backend/` directory with the following variables:

```env
# MongoDB Connection String
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/jobportal

# JWT Secret Key
SECRET_KEY=your_super_secret_jwt_key

# Cloudinary Configuration
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret

# Server Port (optional, defaults to 8000)
PORT=8000
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

---

### Running the App

**Start the Backend Server** (runs on `http://localhost:8000`)
```bash
cd backend
npm run dev
```

**Start the Frontend Dev Server** (runs on `http://localhost:5174`)
```bash
cd frontend
npm run dev
```

Now open your browser and navigate to **[http://localhost:5174](http://localhost:5174)** 🎉

---

## 📡 API Endpoints

### User Routes — `/api/v1/user`
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| `POST` | `/register` | Register a new user (student/recruiter) | ❌ |
| `POST` | `/login` | Login and receive JWT cookie | ❌ |
| `GET` | `/logout` | Logout and clear JWT cookie | ✅ |
| `POST` | `/profile/update` | Update profile (bio, skills, photo, resume) | ✅ |

### Company Routes — `/api/v1/company`
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| `POST` | `/register` | Register a new company | ✅ |
| `GET` | `/get` | Get all companies of logged-in recruiter | ✅ |
| `GET` | `/get/:id` | Get a single company by ID | ✅ |
| `PUT` | `/update/:id` | Update company info & logo | ✅ |

### Job Routes — `/api/v1/job`
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| `POST` | `/post` | Post a new job listing | ✅ |
| `GET` | `/get` | Get all jobs (with keyword search) | ❌ |
| `GET` | `/getadminjobs` | Get jobs posted by logged-in recruiter | ✅ |
| `GET` | `/get/:id` | Get job details by ID | ❌ |

### Application Routes — `/api/v1/application`
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| `GET` | `/apply/:id` | Apply for a job by ID | ✅ |
| `GET` | `/get` | Get all jobs applied by the student | ✅ |
| `GET` | `/:id/applicants` | Get all applicants for a job | ✅ |
| `POST` | `/status/:id/update` | Update application status | ✅ |

---

## 🗄️ Database Models

### User
| Field | Type | Description |
|-------|------|-------------|
| `fullname` | String | User's full name |
| `email` | String | Unique email address |
| `phoneNumber` | Number | Contact number |
| `password` | String | Bcrypt-hashed password |
| `role` | Enum | `student` or `recruiter` |
| `profile.bio` | String | Short bio |
| `profile.skills` | [String] | Array of skills |
| `profile.resume` | String | Cloudinary URL for resume |
| `profile.profilePhoto` | String | Cloudinary URL for profile photo |

### Job
| Field | Type | Description |
|-------|------|-------------|
| `title` | String | Job title |
| `description` | String | Job description |
| `requirements` | [String] | List of required skills |
| `salary` | Number | Salary in LPA |
| `location` | String | Job location |
| `jobType` | String | Full-time, Part-time, etc. |
| `experienceLevel` | Number | Years of experience required |
| `position` | Number | Number of open positions |
| `company` | ObjectId | Reference to Company |
| `created_by` | ObjectId | Reference to User (recruiter) |
| `applications` | [ObjectId] | Array of Application references |

### Company
| Field | Type | Description |
|-------|------|-------------|
| `name` | String | Unique company name |
| `description` | String | Company description |
| `website` | String | Company website URL |
| `location` | String | Company location |
| `logo` | String | Cloudinary URL for company logo |
| `userId` | ObjectId | Reference to recruiter |

### Application
| Field | Type | Description |
|-------|------|-------------|
| `job` | ObjectId | Reference to Job |
| `applicant` | ObjectId | Reference to User (student) |
| `status` | Enum | `pending`, `accepted`, `rejected` |

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m 'Add some amazing feature'`
4. **Push** to the branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

Made with ❤️ by [Chetan Sharma](https://github.com/30Chetan)

⭐ **Star this repo** if you found it helpful!

</div>
