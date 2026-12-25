# Smart Healthcare Appointment System

A beginner-to-intermediate full-stack project for a Software Developer portfolio.

## Tech Stack
- Backend: Java 17, Spring Boot 3, Spring Security, JWT, Spring Data JPA
- Frontend: React.js + Vite
- Database: PostgreSQL
- API testing: Postman
- Build tools: Maven, npm
- Version control: Git/GitHub

## Main Features
- Patient and doctor registration/login
- JWT-based authentication
- Role-based access control
- Doctor listing and specialty search
- Doctor availability
- Appointment booking and cancellation
- Patient appointment history
- Doctor appointment management
- PostgreSQL persistence
- RESTful APIs
- Simple responsive React UI

## Project Structure
```text
smart-healthcare-appointment-system/
├── backend/
└── frontend/
```

## 1. Database
Create a PostgreSQL database:
```sql
CREATE DATABASE healthcare_db;
```

The backend uses `ddl-auto=update`, so tables are created automatically.

## 2. Backend
Requirements: Java 17+ and Maven.

```bash
cd backend
mvn spring-boot:run
```

Backend runs on `http://localhost:8080`.

Default database settings are in:
`backend/src/main/resources/application.properties`

Change username/password to match your PostgreSQL installation.

## 3. Frontend
Requirements: Node.js 18+.

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on the Vite URL shown in the terminal, normally `http://localhost:5173`.

## 4. Demo Flow
1. Register as a doctor.
2. Register as a patient.
3. Login as patient.
4. Browse doctors and book an appointment.
5. Login as doctor and view/update appointments.

## API Overview

### Auth
- `POST /api/auth/register`
- `POST /api/auth/login`

### Doctors
- `GET /api/doctors`
- `GET /api/doctors?specialty=Cardiology`
- `GET /api/doctors/{id}`

### Appointments
- `POST /api/appointments`
- `GET /api/appointments/my`
- `GET /api/appointments/doctor`
- `PATCH /api/appointments/{id}/status`
- `DELETE /api/appointments/{id}`

## Resume Description
**Smart Healthcare Appointment System | React.js, Spring Boot, PostgreSQL, REST API, JWT**
- Developed a full-stack healthcare platform for doctor discovery, appointment booking, and appointment management.
- Implemented JWT authentication and role-based access for patients and doctors.
- Built REST APIs with Spring Boot and PostgreSQL for users, doctors, availability, and appointments.

## Important
This is an educational portfolio project. It does not provide medical advice and should not be used as a production healthcare system without additional security, privacy, audit, compliance, and infrastructure work.
