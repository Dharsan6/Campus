# CampusOne AI

Intelligent campus administration and academic portal platform built for **Sri Eshwar College of Engineering** with role-based workspaces, academic tracking, AI-assisted querying, and Dockerized deployment.

## Core Architecture

- **Frontend:** React 18, Vite, Tailwind CSS, React Router, Axios (`frontend/`)
- **Backend:** Java 21, Spring Boot 3.5.6, Spring Security (JWT access + refresh tokens), Spring Data JPA, Apache POI (`backend/`)
- **Database:** MySQL 8.0 (`backend/seed.sql` for sample academic/test data)
- **Reverse Proxy & Deployment:** Nginx (`frontend/nginx.conf`) + Docker Compose (`docker-compose.yml` / `docker-compose.images.yml`)
- **AI Integration (Optional):** Google Gemini (`GEMINI_ENABLED`, `GEMINI_API_KEY`, `GEMINI_MODEL`)

## Role-Based Portals

- **Admin (`/admin`)**: User management, departments, AI/Excel account creation, college performance reports, AI assistant, history, security/activity logs, and settings.
- **HOD (`/hod`)**: Department oversight plus full staff academic tools and cross-department staff access management (`/hod/staff-access`).
- **Staff (`/staff`)**: Student directory, attendance, internal/semester marks, timetable, study materials, announcements, placement readiness, analytics, and AI assistant (with multi-department switching).
- **Student (`/student`)**: Dashboard, attendance, marks, timetable, announcements, study materials, events, profile (skills, LeetCode/SkillRack, resume), and AI assistant.

## Configuration

1. Copy the Docker environment template and fill in strong secrets:
   ```bash
   cp .env.docker.example .env
   ```
2. For local backend development, copy `backend/.env.example` to `backend/.env` and configure MySQL, `JWT_SECRET`, and optional `GEMINI_*` / `SMTP_*` variables.

## Running with Docker Compose

Build and start from source:
```bash
docker compose up -d --build
```

Or run using prebuilt Docker Hub images:
```bash
docker compose -f docker-compose.images.yml pull
docker compose -f docker-compose.images.yml up -d
```

The frontend is served on `http://localhost:8088` (proxying `/api/` to `backend:8080`).

> **Note:** Ensure the Java sources under `backend/src/main/java/com/campusone/` and page components under `frontend/src/pages/` are present before running a source build (`mvn package` / `vite build`).
