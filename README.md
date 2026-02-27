# 🎓 CCS Management System

A comprehensive College of Computing Studies (CCS) Management System built with **React** (Frontend) and **Laravel** (Backend API). This system manages student and faculty profiles, tracks participation in events and organizations, handles violations, and manages event assignments—all with a clean, modern interface.

---

## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Database Schema](#database-schema)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Backend (Laravel) Setup](#backend-laravel-setup)
  - [Frontend (React) Setup](#frontend-react-setup)
- [API Documentation](#api-documentation)
- [Folder Structure](#folder-structure)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

### 👨‍🎓 Student Module
- Complete student profiling (basic info, contact details, guardian information)
- Academic tracking (program, year level, sections, enrollment status)
- Sports participation management
- Violation records management

### 👨‍🏫 Faculty Module
- Faculty profiling with professional background
- Tenure tracking (date hired)
- Event assignment management
- Role-based access (Professor, Coach, Adviser, Organizer)

### 📊 Audit Trail System
- Track student participation in events
- Monitor officerships and organizational memberships
- Historical record of all activities with timestamps

### 🏆 Event Management
- Create and manage CCS events
- Assign faculty to events with specific roles
- Track event status (Upcoming, Ongoing, Finished)

### ⚠️ Violation Management
- Record student violations
- Link violations to specific events/participations
- Track resolution status (Faculty violations are **NOT** recorded here)

---

## 🛠 Tech Stack

### Frontend (React)
| Technology | Purpose |
|:---|:---|
| **React 18** | UI Library |
| **React Router DOM** | Navigation and routing |
| **Axios** | HTTP client for API requests |
| **Tailwind CSS** | Styling and responsive design |
| **React Query** | Server state management |
| **React Hook Form** | Form handling and validation |
| **Zod** | Schema validation |
| **Recharts** | Data visualization and analytics |
| **date-fns** | Date manipulation |
| **React Hot Toast** | Notification system |

### Backend (Laravel)
| Technology | Purpose |
|:---|:---|
| **Laravel 11** | PHP Framework |
| **Laravel Sanctum** | API authentication |
| **MySQL 8.0** | Database |
| **Eloquent ORM** | Database object-relational mapping |
| **Laravel DataTables** | Server-side processing for tables |
| **Laravel Excel** | Import/export functionality |
| **Laravel Permissions** | Role-based access control (RBAC) |
| **Laravel Telescope** | Debugging and monitoring |
| **Laravel Horizon** | Queue management |

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Browser                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    React Frontend (Port 3000)                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Pages      │  │  Components  │  │   Services   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Requests                            │
│                  (Axios - Sanctum Token)                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  Laravel Backend (Port 8000)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Routes     │  │  Controllers │  │ Middleware   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Models     │  │  Resources   │  │   Policies   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     MySQL Database                           │
│                    (11 Tables + Relations)                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🗄 Database Schema

The system uses 11 interconnected tables:

| Table | Description |
|:---|:---|
| `users` | System login credentials and roles |
| `students` | Student profile information |
| `guardians` | Guardian/emergency contact details |
| `faculty` | Faculty profile and professional info |
| `programs` | Academic programs offered |
| `student_academic_info` | Student academic status history |
| `sports` | List of available sports |
| `events` | CCS event details |
| `student_participations` | **Audit trail** for student activities |
| `violations` | Student violation records |
| `event_assignments` | Faculty event assignments |

> 📊 **Full ERD Diagram**: See [ERD.md](./docs/ERD.md) for complete entity relationship diagram

---

## ✅ Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **PHP** (v8.2 or higher) - [Download](https://www.php.net/downloads)
- **Composer** (v2.5 or higher) - [Download](https://getcomposer.org/)
- **MySQL** (v8.0 or higher) - [Download](https://www.mysql.com/downloads/)
- **Git** - [Download](https://git-scm.com/downloads)
- **npm** or **yarn** (comes with Node.js)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/ccs-management-system.git
cd ccs-management-system
```

---

### 2. Backend (Laravel) Setup

#### Navigate to backend directory
```bash
cd backend
```

#### Install PHP dependencies
```bash
composer install
```

#### Create environment file
```bash
cp .env.example .env
```

#### Configure Database in `.env`
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ccs_management
DB_USERNAME=root
DB_PASSWORD=yourpassword
```

#### Generate application key
```bash
php artisan key:generate
```

#### Run migrations and seeders
```bash
php artisan migrate --seed
```

#### Install Sanctum for API authentication
```bash
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

#### Create storage link (for file uploads)
```bash
php artisan storage:link
```

#### Start Laravel development server
```bash
php artisan serve
```
The API will be available at `http://localhost:8000`

---

### 3. Frontend (React) Setup

#### Open a new terminal and navigate to frontend directory
```bash
cd frontend
```

#### Install npm dependencies
```bash
npm install
# or
yarn install
```

#### Create environment file
```bash
cp .env.example .env
```

#### Configure API URL in `.env`
```env
VITE_API_URL=http://localhost:8000/api
VITE_APP_NAME="CCS Management System"
```

#### Start React development server
```bash
npm run dev
# or
yarn dev
```
The app will be available at `http://localhost:5173`

---

## 📡 API Documentation

The API follows RESTful conventions. All endpoints require authentication except login/register.

### Authentication Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| POST | `/api/login` | User login |
| POST | `/api/logout` | User logout (auth required) |
| GET | `/api/user` | Get authenticated user |

### Student Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| GET | `/api/students` | List all students |
| POST | `/api/students` | Create new student |
| GET | `/api/students/{id}` | Get student details |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |
| GET | `/api/students/{id}/participations` | Get student's audit trail |
| GET | `/api/students/{id}/violations` | Get student's violations |

### Faculty Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| GET | `/api/faculty` | List all faculty |
| POST | `/api/faculty` | Create new faculty |
| GET | `/api/faculty/{id}` | Get faculty details |
| PUT | `/api/faculty/{id}` | Update faculty |
| GET | `/api/faculty/{id}/assignments` | Get faculty's event assignments |

### Event Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| GET | `/api/events` | List all events |
| POST | `/api/events` | Create new event |
| GET | `/api/events/{id}` | Get event details |
| PUT | `/api/events/{id}` | Update event |
| POST | `/api/events/{id}/assign-faculty` | Assign faculty to event |

### Audit Trail Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| GET | `/api/participations` | List all participations |
| POST | `/api/participations` | Record new participation |
| GET | `/api/participations/{id}` | Get participation details |
| PUT | `/api/participations/{id}` | Update participation |

### Violation Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| GET | `/api/violations` | List all violations |
| POST | `/api/violations` | Record new violation |
| GET | `/api/violations/{id}` | Get violation details |
| PUT | `/api/violations/{id}` | Update violation |
| PATCH | `/api/violations/{id}/status` | Update violation status |

> 📘 **Full API Documentation**: See [API.md](./docs/API.md) for complete request/response examples

---

## 📁 Folder Structure

```
ccs-management-system/
│
├── backend/                     # Laravel Application
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/    # API Controllers
│   │   │   │   ├── AuthController.php
│   │   │   │   ├── StudentController.php
│   │   │   │   ├── FacultyController.php
│   │   │   │   ├── EventController.php
│   │   │   │   └── ...
│   │   │   ├── Middleware/     # Auth, CORS, etc.
│   │   │   └── Requests/       # Form Requests
│   │   ├── Models/             # Eloquent Models
│   │   │   ├── User.php
│   │   │   ├── Student.php
│   │   │   ├── Faculty.php
│   │   │   ├── Event.php
│   │   │   └── ...
│   │   ├── Policies/           # Authorization Policies
│   │   └── Providers/          # Service Providers
│   ├── database/
│   │   ├── migrations/         # Database migrations
│   │   └── seeders/            # Database seeders
│   ├── routes/
│   │   └── api.php             # API routes
│   ├── .env
│   └── composer.json
│
├── frontend/                    # React Application
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── assets/             # Images, fonts, etc.
│   │   ├── components/         # Reusable components
│   │   │   ├── common/         # Button, Input, Modal, etc.
│   │   │   ├── layout/         # Header, Sidebar, Footer
│   │   │   ├── students/       # Student-specific components
│   │   │   └── faculty/        # Faculty-specific components
│   │   ├── pages/              # Page components
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Students.jsx
│   │   │   ├── Faculty.jsx
│   │   │   ├── Events.jsx
│   │   │   ├── AuditTrail.jsx
│   │   │   └── Login.jsx
│   │   ├── hooks/              # Custom React hooks
│   │   ├── services/           # API service layer
│   │   │   ├── api.js          # Axios configuration
│   │   │   ├── auth.js
│   │   │   ├── students.js
│   │   │   └── ...
│   │   ├── utils/              # Helper functions
│   │   ├── context/            # React Context providers
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env
│   ├── tailwind.config.js
│   └── package.json
│
├── docs/                        # Documentation
│   ├── ERD.md
│   ├── API.md
│   └── DATA_MAPPING.md
│
└── README.md                    # This file
```

---

## 🔐 Environment Variables

### Backend (.env)
```env
APP_NAME="CCS Management System"
APP_ENV=local
APP_KEY=base64:...
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ccs_management
DB_USERNAME=root
DB_PASSWORD=

SANCTUM_STATEFUL_DOMAINS=localhost:5173
SESSION_DOMAIN=localhost
```

### Frontend (.env)
```env
VITE_API_URL=http://localhost:8000/api
VITE_APP_NAME="CCS Management System"
```

---

## 🖥 Running the Application

### Development Mode

**Terminal 1 (Backend):**
```bash
cd backend
php artisan serve
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm run dev
```

Visit `http://localhost:5173` in your browser.

### Default Login Credentials

| Role | Email | Password |
|:---|:---|:---|
| Admin | admin@ccs.edu | password |
| Faculty | faculty@ccs.edu | password |
| Student | student@ccs.edu | password |

---

## 🧪 Testing

### Backend Tests
```bash
cd backend
php artisan test
```

### Frontend Tests
```bash
cd frontend
npm run test
npm run test:coverage  # with coverage report
```

---

## 📦 Deployment

### Backend (Laravel) Deployment
```bash
# Set production environment
cp .env.production .env

# Optimize Laravel
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Run migrations
php artisan migrate --force
```

### Frontend (React) Deployment
```bash
cd frontend
npm run build
# Upload the 'dist' folder to your web server
```

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Coding Standards
- **PHP**: Follow PSR-12 coding standards
- **JavaScript/React**: Use ESLint configuration provided
- **Database**: Always create migrations for schema changes

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- College of Computing Studies department for requirements
- Laravel and React communities for excellent documentation
- All contributors who will help improve this system

---

