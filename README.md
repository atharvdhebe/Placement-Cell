# Placement Cell – MERN Stack Application

A full-stack web application designed to simplify college placement activities by connecting students and placement administrators through a common digital platform.

**Project Maintainer:** Atharv Dhebe  
**GitHub:** [atharvdhebe](https://github.com/atharvdhebe)  
**Repository:** [Placement-Cell](https://github.com/atharvdhebe/Placement-Cell)

## 1. Problem Statement

College placement teams often manage student profiles, job opportunities, applications, announcements and feedback using separate spreadsheets or communication channels. This can make information difficult to track and maintain.

Placement Cell brings these activities into a single web application with separate student and administrator dashboards.

## 2. Core Features

### Student module

- Student login using college ID and password.
- View and update student profiles.
- Upload a profile picture.
- Browse available placement and job opportunities.
- Apply for jobs and view submitted applications.
- Submit placement-related feedback.
- View placement events and recruitment information.

### Administrator module

- Administrator login.
- Create student accounts and view student profiles.
- Create, view and delete job postings.
- View applicants for job opportunities.
- View student feedback.
- Add and view placement events; event deletion is implemented but requires authorization testing.

### Public pages

- Home page and placement information.
- Recruitment process and recruiter information.
- Team and contact pages.

## 3. Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Next.js 15, CSS, Bootstrap |
| State management | Redux Toolkit, React Redux, Redux Persist |
| API communication | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | bcrypt password hashing and application-managed tokens |
| File uploads | Multer |
| Development | Git, GitHub, VS Code, Code0 (assessment development tool) |

The project follows a MERN architecture with Next.js as the React frontend framework.

## 4. Application Architecture

```mermaid
flowchart LR
    U[Student / Administrator] --> F[React + Next.js Frontend]
    F -->|Axios HTTP requests| E[Express REST API]
    E --> C[Controllers]
    C --> M[Mongoose Models]
    M --> D[(MongoDB)]
    C --> S[Local file storage]
    E -->|JSON responses| F
```

The frontend renders pages and manages application state. The Express backend processes API requests, validates input, interacts with Mongoose models and sends responses to the frontend. MongoDB stores student accounts, profiles, job posts, applications, events and feedback.

## 5. Project Structure

```text
Placement-Cell/
├── backend/
│   ├── controllers/        # Business logic and API handlers
│   ├── models/             # MongoDB schemas
│   ├── routes/             # Express API route definitions
│   ├── seeds/              # Development sample records
│   ├── api.http            # API request examples
│   ├── server.js           # Express server and MongoDB connection
│   └── package.json
├── frontend/
│   ├── public/             # Images and static documents
│   ├── src/
│   │   ├── Components/      # Reusable UI components
│   │   ├── config/          # API configuration and Redux setup
│   │   ├── hooks/
│   │   ├── layout/
│   │   └── pages/           # Public pages and dashboards
│   ├── next.config.mjs
│   └── package.json
├── .gitignore
└── README.md
```

## 6. Installation and Local Setup

### Prerequisites

- Node.js (a supported release compatible with the project; Node.js 22 is a reasonable starting point)
- npm
- Git
- MongoDB installed locally or a MongoDB Atlas database
- VS Code

### Step 1: Clone the repository

```bash
git clone https://github.com/atharvdhebe/Placement-Cell.git
cd Placement-Cell
```

### Step 2: Configure and start the backend

Open a terminal in the repository.

```bash
cd backend
npm install
```

Create a file named `.env` inside the `backend` directory:

```env
DB_URL=mongodb://127.0.0.1:27017/placement_cell
```

For MongoDB Atlas, replace the example with your own connection string. Do not commit credentials or the `.env` file to GitHub.

Ensure MongoDB is running and start the backend:

```bash
npm run dev
```

The supplied backend uses port 8080. Verify that the API is responding by opening:

```text
http://localhost:8080/
```

The health endpoint is designed to return `{"message":"RUNNING"}`.

### Step 3: Start the frontend

Open a second terminal in the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

The current API base URL is configured in:

```text
frontend/src/config/index.jsx
```

It points to `http://localhost:8080` by default. If deploying the application, configure a secure environment-dependent API URL and restrict backend CORS to the intended frontend origin.

### Step 4: Prepare development accounts

The backend contains sample data scripts:

```bash
# From the backend folder, with an empty local test database
node seeds/seedAdminRecord.js
node seeds/seedStudentRecords.js
```

Review the seed files before running them. Use an isolated development database, never seed production data, and replace any sample passwords with private test credentials. Student profiles may need to be created separately through the administrator's student-creation workflow if a seeded account has no associated profile.

If profile uploads fail because a folder is missing, create a local `backend/uploads` folder and review the upload configuration in `backend/routes/student.routes.js`.

## 7. REST API Overview

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Backend health check |
| POST | `/login` | Student login |
| POST | `/adminlogin` | Administrator login |
| POST | `/createstudent` | Create student record |
| GET | `/get_my_profile` | Retrieve student profile |
| POST | `/update_profile_data` | Update student profile |
| POST | `/createpost` | Create job posting |
| GET | `/allposts` | List job postings |
| POST | `/apply` | Submit a job application |
| GET | `/get_my_applications` | View a student's applications |
| POST | `/get_applicants_for_job` | View applicants for a job |
| POST | `/submit_feedback` | Submit feedback |
| GET | `/admin/get_feedbacks` | View feedback |
| GET | `/all` | List events |
| POST | `/add` | Add event |
| DELETE | `/delete/:event_id` | Delete event |

Refer to the route and controller files or `backend/api.http` for exact request parameters. Authorization behavior must be verified before exposing this API publicly.

## 8. Validation and Error Handling

The supplied code includes several checks, including:

- Required login credentials.
- Duplicate student IDs or email addresses during student creation.
- Required job posting fields and future-date deadline validation.
- Duplicate application checks.
- Token checks for selected student and administrator operations.
- HTTP responses for missing records, invalid requests and server errors.

These checks should be independently tested and strengthened where necessary. A consistent authorization middleware, input validation layer and centralized error handler are recommended improvements.

## 9. Screenshots and Demonstration

Add screenshots taken after running the application. Use only test data and avoid exposing personal information, credentials or real student records.

| Screenshot | File to add to the repository |
| --- | --- |
| Home page | `screenshots/home.png` |
| Login page | `screenshots/login.png` |
| Student dashboard | `screenshots/student-dashboard.png` |
| Administrator dashboard | `screenshots/admin-dashboard.png` |
| Job application workflow | `screenshots/job-application.png` |

**Demo link:** Not yet provided. Add your own screen recording or a verified deployment URL.

## 10. Testing

The table below lists the manual test plan. Update each result after actually executing the test. The supplied backend's npm test script is a placeholder, so this version does not claim an automated test suite or completed test run.

| Test case | Expected result | Actual result |
| --- | --- | --- |
| Backend health check | HTTP 200 and RUNNING response | Pending |
| Valid student login | Student can access the dashboard | Pending |
| Invalid login | Clear error response | Pending |
| Profile editing | Changes are saved in MongoDB | Pending |
| Valid admin login | Administrator dashboard opens | Pending |
| Create job post | Valid opportunity is stored | Pending |
| Invalid job deadline | Past or invalid deadline is rejected | Pending |
| Submit job application | Application is recorded | Pending |
| Repeat application | Duplicate request is rejected | Pending |
| Submit feedback | Feedback is saved | Pending |
| Unauthorized API request | Protected operations are denied | Pending |
| Mobile layout | Key pages remain usable on small screens | Pending |

For API testing, review `backend/api.http` and use its appropriate requests against the local test server. For frontend verification, run `npm run build` from the frontend folder and resolve any build errors.

## 11. Known Limitations and Future Improvements

- The supplied frontend uses a hard-coded local API URL and the backend uses a fixed port.
- CORS is broadly enabled; restrict allowed origins before deployment.
- Some administrative endpoints and event deletion need a consistent authorization review.
- Profile uploads use local disk storage; validate file type and size, and consider persistent storage for deployment.
- Ensure authentication responses exclude passwords and other sensitive fields.
- Add comprehensive automated tests, input schemas, centralized error handling and database indexes where appropriate.
- Use only anonymized demonstration data, and confirm permission before publishing any institutional documents or photos.
- No deployment or successful runtime test has yet been independently documented in this README.

## 12. Code0 AI Development Tool – Assessment Activity Log

Code0 is required by the hiring assessment. Install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=frigga.code0), open the authorized project in VS Code, configure the extension, and use it during your own development work.

The following five activities are a **proposed log, not a claim that Code0 has already been used**. Replace each placeholder with your actual Code0 prompt, assistance, independently verified evidence, outcome and commit or screenshot reference.

| Activity | Suggested Code0 task | Independent verification to perform | Actual outcome / evidence |
| --- | --- | --- | --- |
| 1. Codebase analysis | Map the React frontend, Express routes and Mongoose models. | Trace a request from the frontend to the database and explain each relevant file. | Pending – add actual findings |
| 2. Input validation | Review student account creation and job posting fields. | Test missing, duplicate and invalid input against the API. | Pending – add actual changes and results |
| 3. API error handling | Review invalid IDs, database failures and error responses. | Reproduce invalid requests and verify safe response messages and status codes. | Pending – add actual changes and results |
| 4. Authentication and authorization | Review protected routes and recommend role-based checks. | Test student and administrator permissions using test accounts. | Pending – add actual changes and results |
| 5. Testing and bug fixing | Propose tests for login, profile updates and job applications. | Run the tests, review results and fix any observed failures. | Pending – add actual changes and results |

For each completed activity, record:

- Date and Code0 prompt:
- Assistance provided:
- Files changed:
- Independent verification and actual result:
- Commit link or screenshot:

Include three to five genuinely completed activities before submitting the assessment.

## 13. Attribution and Contributions

- **Maintainer:** Atharv Dhebe – [GitHub profile](https://github.com/atharvdhebe).
- **Upstream project:** Adapted from [the original Placement Cell repository](https://github.com/aditi-giri/placement-cell). Original authorship remains with the upstream creator and contributors.
- **Development contributions:** Document the features, fixes and tests implemented independently by Atharv Dhebe, with their commit references.

Reuse and redistribution are subject to the upstream project's permissions. This documentation distinguishes the existing project from the maintainer's own assessment contributions.

## 14. License

The supplied backend package metadata declares the ISC license. Confirm the original project's license and permissions for code, images and other assets before redistributing or publicly deploying the application.
