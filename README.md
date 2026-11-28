# Job Portal and Recruitment Platform

A full-stack MERN application where **recruiters** post jobs and manage applicants, and **job seekers** search, filter and apply. Access is controlled with JWT authentication, protected routes and role-based permissions.

**Live demo:** <add link, or delete this line if not deployed>
**Demo login:** <add a test recruiter and test job seeker, if you want visitors to try it>

![Screenshot](docs/screenshot.png)

## Features

### Job seekers
- Register, log in and browse jobs
- Search and filter job listings
- Apply to jobs and track application status

### Recruiters
- Post and manage jobs
- View applicants for each job and update their status (<accept or reject: keep what you built>)

### Platform
- **JWT authentication** with protected routes
- **Role-based access control (RBAC):** token and role checks in middleware on the API routes
- **MongoDB indexes** on job search fields

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js, Express |
| Database | MongoDB |
| Auth | JSON Web Tokens (JWT) |

## Architecture

```mermaid
flowchart LR
    Browser[React app] -->|REST API + JWT| API[Express API]
    API --> Auth[Auth and role middleware]
    Auth --> Routes[Jobs and applications routes]
    Routes --> DB[(MongoDB)]
```

## Getting started

### Prerequisites
- Node.js 18 or newer
- A MongoDB database (local or Atlas)

### Run it
```bash
git clone <repository-url>
cd <repository-folder>

# backend
cd backend
npm install
cp .env.example .env
npm run dev

# frontend (in a second terminal)
cd frontend
npm install
npm run dev
```

### Environment variables
| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign tokens |
| `PORT` | Backend port |
| <add the rest from your `.env.example`> | |

## API overview

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `<path>` | Public | Register |
| POST | `<path>` | Public | Log in |
| GET | `<path>` | Public | List and search jobs |
| POST | `<path>` | Recruiter | Create a job |
| POST | `<path>` | Job seeker | Apply to a job |
| <add the rest> | | | |

## Search performance
I added indexes on the job search fields and checked the query plan with `explain("executionStats")`.

| Records | Without index | With index |
|---|---|---|
| <your count> | <your ms> | <your ms> |

<Fill in your measured numbers, or delete this section.>

## What I learned
- How JWT authentication works end to end: signing, storing, verifying and expiry
- How to protect routes and check roles in middleware
- How indexes change MongoDB query plans
- <add one or two things you learned yourself>


---
  
### 🛠️ Technical Arsenal

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![Power Bi](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

---

### 📫 Connect with me:
* **Email:** [anushrinamdeo.01@gmail.com](mailto:anushrinamdeo.01@gmail.com) 
* **Portfolio:** https://anushrinamdeo-portfolio.vercel.app
  

*"Building systems that are as resilient as they are insightful."*
