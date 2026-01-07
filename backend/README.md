# Problem 2: Backend Developer Challenge

## Task

Complete CRUD operations for Student Management in `/src/modules/students/students-controller.js`

---

## What Was Implemented

### 1. Full CRUD Controller Implementation

Implemented all 5 handler functions that were previously empty stubs:

| Operation          | Endpoint                    | Handler                  |
| ------------------ | --------------------------- | ------------------------ |
| List all students  | `GET /students`             | `handleGetAllStudents`   |
| Create student     | `POST /students`            | `handleAddStudent`       |
| Get student detail | `GET /students/:id`         | `handleGetStudentDetail` |
| Update student     | `PUT /students/:id`         | `handleUpdateStudent`    |
| Change status      | `POST /students/:id/status` | `handleStudentStatus`    |

### 2. Added DELETE Endpoint (Full CRUD)

Extended the existing implementation to include delete functionality as specified in the API documentation:

| File       | Change                                         |
| ---------- | ---------------------------------------------- |
| Router     | Added `DELETE /:id` route                      |
| Controller | Added `handleDeleteStudent` handler            |
| Service    | Added `deleteStudent` function with validation |
| Repository | Added `removeStudent` database query           |

> **Note:** Delete functionality is backend-only — no delete button exists in the frontend UI.

---

## Bug Fix Applied

### Update endpoint field name mismatch

|            |                                                                                       |
| ---------- | ------------------------------------------------------------------------------------- |
| **Issue**  | The stored procedure expected `userId` but the controller was passing `id`            |
| **Impact** | Updates were treated as inserts, causing "Email already exists" errors                |
| **Fix**    | Changed `{ ...payload, id }` to `{ ...payload, userId: id }` in `handleUpdateStudent` |

---

## Frontend Bug Identified (Not Fixed - Out of Scope)

### Roll field type mismatch

|                   |                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------- |
| **Location**      | `frontend/src/domains/student/components/views/student-account-edit.tsx`                |
| **Issue**         | Backend returns `roll` as INTEGER, but frontend Zod schema expects STRING               |
| **Impact**        | When editing a student, validation fails until the user manually changes the roll field |
| **Suggested Fix** | Convert `roll` to string when loading data in the `useEffect`                           |

---

## How to Test

### 1. Start the database

```bash
# From project root
docker-compose up -d
```

### 2. Start the backend

```bash
cd backend
npm install
npm start
```

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

### 4. Access the application

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:5007
- **Demo Credentials:**
  - Email: `admin@school-admin.com`
  - Password: `3OU4zn3q6Zh9`

### 5. Test via Postman / cURL

```
GET    http://localhost:5007/api/v1/students           # List all
POST   http://localhost:5007/api/v1/students           # Create
GET    http://localhost:5007/api/v1/students/:id       # Get detail
PUT    http://localhost:5007/api/v1/students/:id       # Update
POST   http://localhost:5007/api/v1/students/:id/status   # Change status
DELETE http://localhost:5007/api/v1/students/:id       # Delete
```

> **Note:** POST/PUT/DELETE requests require authentication cookies and `x-csrf-token` header.
