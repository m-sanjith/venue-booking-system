# Venue Booking System (`VBooker`) — Complete Learning Guide

This guide walks through **every layer, folder, file, schema, API endpoint, component, and workflow** in the `venue-booking-system` project, so you can understand what each piece does and how they fit together.

---

## 1. Project Overview & Tech Stack

**Venue Booking System** is a full-stack web application with **three separate parts** in one repository:

| Part | Folder | Framework / Tech | Purpose | Deployed Target (from code) |
| --- | --- | --- | --- | --- |
| **Backend REST API** | `backend/` | Node.js, Express 5, Mongoose 9, MongoDB, JWT, bcryptjs, CORS | Handles authentication, database operations, business rules, and authorization | `https://venue-booking-system-yktl.onrender.com` (Render) |
| **Student Portal** | `student-frontend/` | React 19, Vite 8, React Router DOM 7 | Lets students sign up, log in, browse venues, submit booking requests, and track statuses | `https://venue-booking-system-pi.vercel.app` (Vercel) |
| **Admin Portal** | `admin-frontend/` | Angular 21 (standalone components), TypeScript 5.9, RxJS | Lets admins log in, add/update/delete venues, and approve/reject student bookings | `https://venue-booking-admin.vercel.app` (Vercel) |

---

## 2. System Architecture

```mermaid
flowchart LR
  Student["Student Browser (React + Vite)"] -->|"HTTPS / JSON + Bearer JWT"| API["Express API (backend/server.js)"]
  Admin["Admin Browser (Angular 21)"] -->|"HTTPS / JSON + Bearer JWT"| API
  Student -.->|"Admin Portal link"| Admin
  Admin -.->|"Logout redirect"| Student
  API -->|"Mongoose ODM"| DB[("MongoDB")]
```

### How the pieces communicate
- Both frontends are **Single Page Applications (SPAs)** that call the same backend REST API over HTTP/JSON.
- Neither frontend talks to MongoDB directly — all data reads/writes go through `backend/server.js`.
- Authentication is **stateless using JWT (JSON Web Tokens)**: the backend signs a token on login, the frontend stores it in `localStorage`, and sends it on protected requests via the `Authorization: Bearer <token>` header.
- **CORS** in `backend/server.js` controls which frontend origins are allowed to call the API from a browser.

---

## 3. Repository Structure

```text
venue-booking-system/
├── backend/                     # Node.js + Express + MongoDB API
│   ├── server.js                # App entry point, middleware, routes, DB connect
│   ├── package.json             # Dependencies and npm scripts
│   ├── middleware/
│   │   └── auth.js              # JWT verification & role guards
│   ├── models/
│   │   ├── Admin.js             # Admin Mongoose schema
│   │   ├── Student.js           # Student Mongoose schema
│   │   ├── Venue.js             # Venue Mongoose schema
│   │   └── Booking.js           # Booking Mongoose schema
│   ├── routes/
│   │   ├── adminRoutes.js       # /api/admin endpoints
│   │   ├── studentRoutes.js     # /api/students endpoints
│   │   ├── venueRoutes.js       # /api/venues endpoints
│   │   └── bookingRoutes.js     # /api/bookings endpoints
│   └── scripts/
│       └── createAdmin.js       # One-off script to seed default admin account
│
├── student-frontend/            # React 19 + Vite 8 Student App
│   ├── index.html               # HTML shell (mounts #root)
│   ├── package.json             # Dependencies and scripts
│   ├── vite.config.js           # Vite bundler config
│   ├── vercel.json              # SPA rewrite rule for Vercel
│   └── src/
│       ├── main.jsx             # React root + BrowserRouter wrapper
│       ├── App.jsx              # Route definitions + login check
│       ├── index.css            # Base reset
│       ├── App.css              # Unused Vite starter stylesheet
│       ├── styles/main.css      # All custom app styles
│       ├── services/api.js      # Fetch helpers for every API call
│       ├── components/
│       │   ├── Navbar.jsx       # Student navigation bar + logout
│       │   └── RequestTable.jsx # Reusable table of booking requests
│       └── pages/
│           ├── Landing.jsx          # Portal selector (Student / Admin)
│           ├── StudentLogin.jsx     # Student sign-in form
│           ├── StudentSignup.jsx    # Student registration form
│           ├── StudentDashboard.jsx # Browse available venues
│           ├── BookVenue.jsx        # Submit a new booking request
│           └── MyRequests.jsx       # View personal booking history/statuses
│
└── admin-frontend/              # Angular 21 Admin App
    ├── angular.json             # Angular build/serve/test configuration
    ├── package.json             # Dependencies and scripts
    ├── vercel.json              # SPA rewrite rule for Vercel
    └── src/
        ├── index.html           # HTML shell (mounts <app-root>)
        ├── main.ts              # Angular SPA bootstrap
        ├── styles.css           # Global styles
        ├── assets/logo.png      # Logo asset
        ├── main.server.ts       # Unused SSR leftover
        ├── server.ts            # Unused SSR leftover
        └── app/
            ├── app.ts               # Root shell component
            ├── app.html             # Hosts <router-outlet>
            ├── app.config.ts        # Router + HttpClient providers
            ├── app.routes.ts        # Angular route definitions
            ├── app.config.server.ts # Unused SSR leftover
            ├── app.routes.server.ts # Unused SSR leftover
            ├── service/
            │   └── admin-api.ts     # Injectable HTTP service for API calls
            ├── admin-navbar/        # Shared navbar used on AdminHome
            └── pages/
                ├── admin-login/     # Admin login page (route: '')
                ├── admin-home/      # Admin dashboard cards (route: 'dashboard')
                ├── add-venue/       # Create venue + base64 image upload
                ├── manage-venues/   # List venues, change status, delete venue
                └── manage-bookings/ # Calendar-grouped view + approve/reject table
```

---

## 4. Deep Dive: Backend (`backend/`)

### 4.1 Entry Point — [server.js](./backend/server.js)
1. Loads environment variables via `require("dotenv").config()`.
2. Creates the Express app and registers **CORS** allowing:
   - `http://localhost:5173`, `http://localhost:5174`, `http://localhost:4200`
   - `process.env.CLIENT_URL` and `process.env.ADMIN_URL`
   - `"https://venue-booking-system-pi.vercel.app"`
   - Methods: `GET, POST, PUT, DELETE, OPTIONS`; Headers: `Content-Type, Authorization`.
3. Configures body parsing with a **10 MB limit** (`express.json({ limit: "10mb" })`) — needed because venue images are sent as **base64 Data URLs** inside JSON payloads rather than multipart file uploads.
4. Adds a health-check endpoint `GET /` returning `{ message: "Venue Booking API running" }`.
5. Mounts the four routers:
   - `/api/students` → `studentRoutes`
   - `/api/admin` → `adminRoutes`
   - `/api/venues` → `venueRoutes`
   - `/api/bookings` → `bookingRoutes`
6. Connects to MongoDB (`process.env.MONGO_URI`). **Only after MongoDB connects** does it call `app.listen(PORT, "0.0.0.0")` (default `PORT = 5000`). If MongoDB fails to connect, the HTTP server never starts listening.

### 4.2 Environment Variables (`backend/.env` — not committed)
| Variable | Required | Default / Fallback | Purpose |
| --- | --- | --- | --- |
| `MONGO_URI` | **Yes** | None | MongoDB connection string |
| `PORT` | No | `5000` | Port for Express server |
| `JWT_SECRET` | **Recommended** | `"supersecretkey"` (student/auth) / `"SECRETKEY"` (admin — mismatch!) | Secret key used to sign and verify JWTs |
| `CLIENT_URL` | No | None | Deployed student frontend origin for CORS |
| `ADMIN_URL` | No | None | Deployed admin frontend origin for CORS |

### 4.3 Authentication & Authorization Middleware — [auth.js](./backend/middleware/auth.js)
Contains three Express middleware functions used to protect routes:
- **`verifyToken`**: Reads `Authorization: Bearer <token>`, verifies it with `jwt.verify(token, process.env.JWT_SECRET || "supersecretkey")`, and attaches the decoded payload (`id`, `role`, and `email` or `username`) to `req.user`. Returns `401` if missing or invalid.
- **`requireAdmin`**: Checks `req.user.role === "admin"`, otherwise returns `403 Admin access only`.
- **`requireStudent`**: Checks `req.user.role === "student"`, otherwise returns `403 Student access only`.

### 4.4 Database Models (Mongoose Schemas)

```mermaid
erDiagram
  STUDENT ||--o{ BOOKING : submits
  VENUE ||--o{ BOOKING : receives

  STUDENT {
    ObjectId _id
    string name
    string email
    string password
    date createdAt
    date updatedAt
  }

  ADMIN {
    ObjectId _id
    string username
    string password
    date createdAt
    date updatedAt
  }

  VENUE {
    ObjectId _id
    string name
    number capacity
    string location
    string description
    string image
    string status
    date createdAt
    date updatedAt
  }

  BOOKING {
    ObjectId _id
    ObjectId studentId
    string studentName
    string studentEmail
    ObjectId venueId
    string venueName
    string eventName
    string date
    string time
    string purpose
    string status
    string adminNote
    date createdAt
    date updatedAt
  }
```

- **[Admin.js](./backend/models/Admin.js)**: `username` (required, unique, trimmed) and `password` (required, bcrypt-hashed). Has `timestamps: true`.
- **[Student.js](./backend/models/Student.js)**: `name` (required, trimmed), `email` (required, unique, trimmed, lowercased), `password` (required, bcrypt-hashed). Has `timestamps: true`.
- **[Venue.js](./backend/models/Venue.js)**:
  - `name` (required, trimmed), `capacity` (number, required), `location` (required, trimmed)
  - `description` (default `""`), `image` (default `""` — stores a **base64 Data URL** string directly in MongoDB)
  - `status`: enum `["Available", "Maintenance", "Closed"]`, default `"Available"`
- **[Booking.js](./backend/models/Booking.js)**:
  - Links to `Student` (`studentId`) and `Venue` (`venueId`, required)
  - **Denormalized fields**: also copies `studentName`, `studentEmail`, and `venueName` directly onto the booking document so booking history remains readable even if a venue is deleted.
  - `eventName`, `date` (string `"YYYY-MM-DD"`), `time` (string `"HH:mm"`), `purpose`
  - `status`: enum `["Pending", "Approved", "Rejected", "Venue Removed"]`, default `"Pending"`
  - `adminNote`: string (default `""`), populated with `"Venue was removed by admin"` when an admin deletes that venue.

### 4.5 Complete API Reference

| Method & Path | Route File | Auth Required | What It Does |
| --- | --- | --- | --- |
| `GET /` | `server.js` | Public | Health check: `{ message: "Venue Booking API running" }` |
| `POST /api/students/signup` | [studentRoutes.js](./backend/routes/studentRoutes.js) | Public | Validates `name`, `email`, `password`; checks duplicate email; hashes password with `bcryptjs` (salt rounds: 10); creates `Student` |
| `POST /api/students/login` | [studentRoutes.js](./backend/routes/studentRoutes.js) | Public | Verifies email & password via `bcrypt.compare`; returns JWT (`role: "student"`, expires in `1d`) + student info |
| `POST /api/admin/login` | [adminRoutes.js](./backend/routes/adminRoutes.js) | Public | Verifies username & password via `bcrypt.compare`; returns JWT (`role: "admin"`, expires in `1d`) + admin info |
| `GET /api/venues` | [venueRoutes.js](./backend/routes/venueRoutes.js) | Public | Lists all venues sorted newest-first (`createdAt: -1`) |
| `POST /api/venues` | [venueRoutes.js](./backend/routes/venueRoutes.js) | Admin JWT | Creates a new venue (`name`, `capacity`, `location`, `description`, `image`) |
| `PUT /api/venues/:id/status` | [venueRoutes.js](./backend/routes/venueRoutes.js) | Admin JWT | Updates venue `status` (`Available` / `Maintenance` / `Closed`) |
| `DELETE /api/venues/:id` | [venueRoutes.js](./backend/routes/venueRoutes.js) | Admin JWT | First marks all bookings for that venue as `status: "Venue Removed"` with `adminNote: "Venue was removed by admin"`, then deletes the venue |
| `POST /api/bookings` | [bookingRoutes.js](./backend/routes/bookingRoutes.js) | Student JWT | Checks venue exists and is `Available`; prevents duplicate booking for the same `venueId` + `date` if any `Pending` or `Approved` booking exists; creates booking using `req.user.id` |
| `GET /api/bookings/my` | [bookingRoutes.js](./backend/routes/bookingRoutes.js) | Student JWT | Lists bookings where `studentId === req.user.id`, newest-first |
| `GET /api/bookings` | [bookingRoutes.js](./backend/routes/bookingRoutes.js) | Admin JWT | Lists **all** student bookings, newest-first |
| `PUT /api/bookings/:id/status` | [bookingRoutes.js](./backend/routes/bookingRoutes.js) | Admin JWT | Updates booking status; when setting `"Approved"`, rejects with `400` if another booking for the same `venueId` + `date` is already `"Approved"` |

### 4.6 Seed Script — [createAdmin.js](./backend/scripts/createAdmin.js)
- There is **no admin signup endpoint** for security. Admins are created via `npm run seed-admin` (`node scripts/createAdmin.js`).
- Connects to `process.env.MONGO_URI`, checks if username `"admin"` exists, and if not, inserts `admin` / `admin123` (bcrypt-hashed).

---

## 5. Deep Dive: Student Frontend (`student-frontend/`)

Built with **React 19 + Vite 8 + React Router DOM 7**.

### 5.1 Bootstrap & Routing
- **[index.html](./student-frontend/index.html)**: Defines `<div id="root">` and loads `/src/main.jsx`.
- **[main.jsx](./student-frontend/src/main.jsx)**: Imports `index.css` and `styles/main.css`, wraps `<App />` in `<StrictMode>` and `<BrowserRouter>`.
- **[App.jsx](./student-frontend/src/App.jsx)**: Defines all routes:
  - `/` → `Landing`
  - `/student/login` → `StudentLogin`
  - `/student/signup` → `StudentSignup`
  - `/student/dashboard` → `StudentDashboard` (guarded by `isLoggedIn`)
  - `/student/book` → `BookVenue` (guarded by `isLoggedIn`)
  - `/student/requests` → `MyRequests` (guarded by `isLoggedIn`)
- **[vercel.json](./student-frontend/vercel.json)**: Rewrites all paths `/(.*)` to `/` so refreshing nested React routes on Vercel doesn't return 404.

### 5.2 API Service — [api.js](./student-frontend/src/services/api.js)
Base URL: `import.meta.env.VITE_API_URL || "https://venue-booking-system-yktl.onrender.com"`.

| Exported Function | HTTP Call | Side Effects |
| --- | --- | --- |
| `registerStudent(studentData)` | `POST /api/students/signup` | Returns parsed JSON |
| `loginStudent(email, password)` | `POST /api/students/login` | On `data.success`, stores `studentLoggedIn`, `studentToken`, `studentName`, `studentEmail` in `localStorage` |
| `logoutStudent()` | None (local only) | Removes all 4 student keys from `localStorage` |
| `getVenues()` | `GET /api/venues` | Returns venue list JSON |
| `createBookingRequest(bookingData)` | `POST /api/bookings` (with Bearer token) | Returns created booking JSON |
| `getMyRequests()` | `GET /api/bookings/my` (with Bearer token) | Returns logged-in student's bookings |

### 5.3 Shared Components
- **[Navbar.jsx](./student-frontend/src/components/Navbar.jsx)**: Blue top bar showing brand title, links to Dashboard / Book Venue / My Requests, logged-in `studentName` from `localStorage`, and a **Logout** button (clears `localStorage` and navigates to `/` with `replace: true`).
- **[RequestTable.jsx](./student-frontend/src/components/RequestTable.jsx)**: Reusable presentational component that takes `requests` prop. Shows an empty-state message if none exist; otherwise renders columns: Venue, Event, Date, Time, Purpose, Status badge (CSS class derived from status, e.g. `venue-removed`), and Admin Note (`-` if empty).

### 5.4 Pages
- **[Landing.jsx](./student-frontend/src/pages/Landing.jsx)**: Entry page with two buttons: **Student Portal** (`/student/login`) and **Admin Portal** (`import.meta.env.VITE_ADMIN_URL || "https://venue-booking-admin.vercel.app"`).
- **[StudentLogin.jsx](./student-frontend/src/pages/StudentLogin.jsx)**: Controlled form (`email`, `password`). Calls `loginStudent()`, navigates to `/student/dashboard` on success, or displays `result.message` error. Has link to signup.
- **[StudentSignup.jsx](./student-frontend/src/pages/StudentSignup.jsx)**: Controlled form (`name`, `email`, `password`, `confirmPassword`). Validates password confirmation client-side, calls `registerStudent()`, shows success message, and redirects to `/student/login` after 1 second.
- **[StudentDashboard.jsx](./student-frontend/src/pages/StudentDashboard.jsx)**: Fetches all venues via `getVenues()` on mount and renders a responsive CSS grid of cards showing image (if present), name, capacity, location, status, and description, plus a CTA button to `/student/book`.
- **[BookVenue.jsx](./student-frontend/src/pages/BookVenue.jsx)**: Loads venues on mount and filters to `status === "Available"` for the dropdown. Pre-fills `studentName` and `studentEmail` from `localStorage`. Restricts the date picker `min` attribute to tomorrow (`getTomorrowDate()`). Submits via `createBookingRequest(form)` and redirects to `/student/requests` after 1 second on success.
- **[MyRequests.jsx](./student-frontend/src/pages/MyRequests.jsx)**: Fetches `getMyRequests()` on mount and passes results to `<RequestTable />`.

### 5.5 Styles
- **[main.css](./student-frontend/src/styles/main.css)**: Holds all styling (blue gradient auth/landing backdrop, card layouts, navbar, responsive venue grid, booking table, colored status pills for `pending`, `approved`, `rejected`, `venue-removed`).
- **[index.css](./student-frontend/src/index.css)**: Minimal height/margin reset.
- **[App.css](./student-frontend/src/App.css)**: Unused Vite template CSS (not imported).

### 5.6 Student `localStorage` Keys
| Key | Written By | Read By |
| --- | --- | --- |
| `studentLoggedIn` | `loginStudent` (`"true"`) | `App.jsx` route guard |
| `studentToken` | `loginStudent` | `api.js` (`Authorization` header) |
| `studentName` | `loginStudent` | `Navbar.jsx`, `BookVenue.jsx` |
| `studentEmail` | `loginStudent` | `BookVenue.jsx` |

---

## 6. Deep Dive: Admin Frontend (`admin-frontend/`)

Built with **Angular 21** using **standalone components** (no `NgModule`).

### 6.1 Bootstrap, Config & Routing
- **[index.html](./admin-frontend/src/index.html)**: Mounts `<app-root>`.
- **[main.ts](./admin-frontend/src/main.ts)**: Calls `bootstrapApplication(App, appConfig)`.
- **[app.config.ts](./admin-frontend/src/app/app.config.ts)**: Provides global error listeners, `provideRouter(routes)`, and `provideHttpClient()`.
- **[app.ts](./admin-frontend/src/app/app.ts)** & `app.html`: Minimal shell rendering `<router-outlet>`.
- **[app.routes.ts](./admin-frontend/src/app/app.routes.ts)**:
  - `''` → `AdminLoginComponent`
  - `'dashboard'` → `AdminHomeComponent`
  - `'add-venue'` → `AddVenueComponent`
  - `'manage-venues'` → `ManageVenuesComponent`
  - `'manage-bookings'` → `ManageBookingsComponent`
- **[angular.json](./admin-frontend/angular.json)**: Configured as a pure client-side SPA (`browser: "src/main.ts"`).
- **[vercel.json](./admin-frontend/vercel.json)**: Rewrites all paths `/(.*)` to `/index.html` for SPA routing.
- **Unused SSR leftovers**: `src/main.server.ts`, `src/server.ts`, `src/app/app.config.server.ts`, `src/app/app.routes.server.ts` remain from initial Angular CLI scaffolding (SSR was removed in favor of static Vercel deployment).

### 6.2 API Service — [admin-api.ts](./admin-frontend/src/app/service/admin-api.ts)
Injectable singleton service (`providedIn: 'root'`) wrapping Angular `HttpClient`.
Base URL: `'https://venue-booking-system-yktl.onrender.com'` (hardcoded).

| Method | HTTP Call | Uses Auth Header? |
| --- | --- | --- |
| `getToken()` | Reads `localStorage.getItem('adminToken')` | — |
| `adminLogin(data)` | `POST /api/admin/login` | No |
| `getVenues()` | `GET /api/venues` | No |
| `addVenue(data)` | `POST /api/venues` | Yes |
| `updateVenueStatus(id, status)` | `PUT /api/venues/:id/status` | Yes |
| `deleteVenue(id)` | `DELETE /api/venues/:id` | Yes |
| `getBookings()` | `GET /api/bookings` | Yes |
| `updateBookingStatus(id, status)` | `PUT /api/bookings/:id/status` | Yes |

### 6.3 Components
- **[AdminNavbarComponent](./admin-frontend/src/app/admin-navbar/admin-navbar.ts)**: Used inside `AdminHomeComponent`. Links to `/dashboard`, `/add-venue`, `/manage-venues`, `/manage-bookings`. Its `logout()` clears `adminToken` and `adminUsername` and redirects the browser back to `https://venue-booking-system-pi.vercel.app`.
- **[AdminLoginComponent](./admin-frontend/src/app/pages/admin-login/admin-login.ts)**: Two-way bound `username` and `password` (`FormsModule`). Trims username, sets loading guard, calls `api.adminLogin()`. On success, stores `adminToken` and `adminUsername` in `localStorage` and navigates to `/dashboard`.
- **[AdminHomeComponent](./admin-frontend/src/app/pages/admin-home/admin-home.ts)**: Checks for `adminToken` in `ngOnInit()` (redirects to `/` if missing). Shows `AdminNavbarComponent` and 3 navigation cards: Add Venue, Manage Venues, Manage Bookings.
- **[AddVenueComponent](./admin-frontend/src/app/pages/add-venue/add-venue.ts)**: Form for `name`, `capacity`, `location`, `description`, and image file input.
  - `onImageSelect()` validates the file is an image and **≤ 2 MB**, then uses `FileReader.readAsDataURL(file)` to convert it into a base64 Data URL for both instant preview and JSON submission.
  - Resets form and triggers `ChangeDetectorRef.detectChanges()` after submission.
  - Uses its own inline topbar (Dashboard / Manage Venues / Logout).
- **[ManageVenuesComponent](./admin-frontend/src/app/pages/manage-venues/manage-venues.ts)**: Checks `adminToken` in `ngOnInit()`. Loads all venues into a table with thumbnail, details, status, three status buttons (**Available**, **Maintenance**, **Closed**), and a **Delete** button (with `confirm()` warning that related bookings will be marked `"Venue Removed"`). Uses `updatingVenueId` and `deletingVenueId` to disable buttons while requests are in flight, and `trackByVenueId` for efficient DOM updates.
- **[ManageBookingsComponent](./admin-frontend/src/app/pages/manage-bookings/manage-bookings.ts)**: Checks `adminToken` in `ngOnInit()`. Loads all bookings and renders **two views** of the same data:
  1. **Booking Calendar View**: `groupBookingsByDate()` buckets bookings into sorted date groups showing time, venue, student, event, purpose, and status tag.
  2. **Management Table**: Full tabular list with **Approve** and **Reject** action buttons. Updates both `bookings` and `groupedBookings` immediately on API success.

### 6.4 Admin `localStorage` Keys
| Key | Written By | Read By |
| --- | --- | --- |
| `adminToken` | `AdminLoginComponent` | `AdminApiService`, `AdminHome`, `ManageVenues`, `ManageBookings` |
| `adminUsername` | `AdminLoginComponent` | Cleared on logout (not currently displayed) |

---

## 7. Key End-to-End Workflows

### 7.1 Authentication & Booking Sequence
```mermaid
sequenceDiagram
  actor Student
  participant React as Student Frontend
  participant API as Express Backend
  participant DB as MongoDB

  Student->>React: Submit Signup Form
  React->>API: POST /api/students/signup
  API->>DB: Save Student (bcrypt hashed password)
  API-->>React: 200 success

  Student->>React: Submit Login Form
  React->>API: POST /api/students/login
  API->>DB: Find Student & compare bcrypt hash
  API-->>React: JWT token + student info
  React->>React: Save token & profile to localStorage

  Student->>React: Submit Booking Form
  React->>API: POST /api/bookings (Bearer JWT)
  API->>API: verifyToken + requireStudent
  API->>DB: Verify venue Available & date unbooked
  API->>DB: Insert Booking (status: Pending)
  API-->>React: Booking created
```

### 7.2 Venue Deletion Cascade
When an admin clicks **Delete** on a venue:
1. `DELETE /api/venues/:id` runs `Booking.updateMany({ venueId }, { status: "Venue Removed", adminNote: "Venue was removed by admin" })`.
2. Then `Venue.findByIdAndDelete(id)` deletes the venue document.
3. Students still see their past booking in **My Requests** with the denormalized `venueName`, red `"Venue Removed"` badge, and admin note explaining what happened.

---

## 8. Running the Project Locally

1. **Configure Backend Environment**: create `backend/.env` with:
   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=a_strong_shared_secret
   PORT=5000
   CLIENT_URL=http://localhost:5173
   ADMIN_URL=http://localhost:4200
   ```
2. **Start Backend** (from `backend/`):
   - `npm install`
   - `npm run seed-admin` (creates `admin` / `admin123` if not already present)
   - `npm run dev` (starts nodemon on port `5000`)
3. **Start Student Frontend** (from `student-frontend/`):
   - Create `student-frontend/.env` with `VITE_API_URL=http://localhost:5000` and `VITE_ADMIN_URL=http://localhost:4200` (otherwise it calls the Render/Vercel URLs)
   - `npm install`
   - `npm run dev` (runs on `http://localhost:5173`)
4. **Start Admin Frontend** (from `admin-frontend/`):
   - Update `apiUrl` in [admin-api.ts](./admin-frontend/src/app/service/admin-api.ts#L8) to `'http://localhost:5000'` for local API testing (or introduce an Angular environment file)
   - `npm install`
   - `npm start` (runs on `http://localhost:4200`)

---

## 9. Known Bugs, Quirks & Things to Improve

While reading every file, these concrete bugs and rough edges stood out — great targets for understanding debugging and improving the project:

| Priority | Location | Issue |
| --- | --- | --- |
| **High** | [App.jsx](./student-frontend/src/App.jsx#L10) | `isLoggedIn` is read from `localStorage` once per render instead of reactively (or inside a `ProtectedRoute` wrapper). Right after login, `navigate("/student/dashboard")` bounces back to `/student/login` until you refresh. |
| **High** | [adminRoutes.js](./backend/routes/adminRoutes.js#L37) vs [auth.js](./backend/middleware/auth.js#L13) | Mismatched JWT fallback secrets: `"SECRETKEY"` vs `"supersecretkey"`. If `JWT_SECRET` isn't set in production, admin tokens fail verification with `401`. |
| **High** | [server.js](./backend/server.js#L40-L51) | `app.listen()` only runs inside `mongoose.connect().then()`. If MongoDB is unreachable, Render never opens the port and requests time out. Also `"https://venue-booking-admin.vercel.app"` isn't in the hardcoded CORS list (relies on `ADMIN_URL` env var). |
| **Medium** | [StudentLogin.jsx](./student-frontend/src/pages/StudentLogin.jsx#L14-L19) & [api.js](./student-frontend/src/services/api.js) | Login has no `try/catch` or loading state, and `api.js` calls `res.json()` blindly without checking `res.ok` or non-JSON responses. |
| **Medium** | [BookVenue.jsx](./student-frontend/src/pages/BookVenue.jsx#L46-L61) | The `if (form.date < tomorrow)` validation runs **after** `await createBookingRequest(form)` instead of before submitting. |
| **Medium** | [bookingRoutes.js](./backend/routes/bookingRoutes.js#L28-L32) | Double-booking check matches `{ venueId, date }` only — ignores `time`, so only one booking per venue per whole day is allowed. |
| **Medium** | [add-venue.ts](./admin-frontend/src/app/pages/add-venue/add-venue.ts) | Missing `ngOnInit()` auth check for `adminToken` (other admin pages redirect to `/`, though the backend still enforces `requireAdmin`). |
| **Low** | [manage-bookings.html](./admin-frontend/src/app/pages/manage-bookings/manage-bookings.html#L28) | `[ngClass]="booking.status.toLowerCase()"` produces two classes (`venue removed`) for `"Venue Removed"` instead of `venue-removed`. |
| **Low** | [admin-navbar.ts](./admin-frontend/src/app/admin-navbar/admin-navbar.ts#L18) vs page topbars | Inconsistent logout behavior: `AdminNavbarComponent` redirects externally to `https://venue-booking-system-pi.vercel.app`, whereas `add-venue`, `manage-venues`, and `manage-bookings` navigate to `/` (admin login). |
| **Low** | [studentRoutes.js](./backend/routes/studentRoutes.js#L5) | Unused import `{ verifyToken, requireStudent }`. |
| **Low** | [student-frontend/src/App.css](./student-frontend/src/App.css) & Angular SSR files | Unused starter files (`App.css`, `main.server.ts`, `server.ts`, `app.config.server.ts`, `app.routes.server.ts`). |
| **Security note** | [studentRoutes.js](./backend/routes/studentRoutes.js#L13) & [adminRoutes.js](./backend/routes/adminRoutes.js#L12) | Both routes `console.log(req.body)`, which prints plaintext passwords to server logs. |
