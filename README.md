# CivicConnect AI – Smart Civic Issue Reporting and Resolution Platform

CivicConnect AI is a full-stack civic engagement platform that helps citizens report local issues, enables administrators to manage complaints, and allows responsible departments to track and resolve reported problems.

The platform combines location-based issue reporting, image uploads, AI-assisted image validation, community participation, and role-based dashboards to improve communication between citizens and civic authorities.

## Key Features

### Citizen Features
- Citizen registration and secure login.
- Report civic issues with descriptions, images and location details.
- View submitted complaints and track their status.
- Discover nearby reported issues.
- Support existing complaints through community voting and confirmations.
- View issue updates and resolution information.

### AI-Assisted Features
- Gemini-powered image validation and issue classification.
- Suggested issue categories and priority levels.
- Fallback handling when AI services are unavailable.
- AI-generated suggestions are advisory and do not replace human review.

### Administrator Features
- Admin dashboard for managing reported issues.
- Review and approve reported complaints.
- Assign issues to responsible departments.
- Monitor issue status and activity.
- Manage platform operations.

### Department Features
- Department dashboard.
- View assigned complaints.
- Update work progress and issue status.
- Upload resolution evidence.
- Track assigned issue activity.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript |
| Styling | Tailwind CSS |
| State Management | Zustand |
| API Communication | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| AI Integration | Google Gemini API |
| Maps | Leaflet |
| File Uploads | Multer |

## Project Structure

```text
CivicConnect-AI/
├── backend/
│   ├── tests/
│   ├── uploads/
│   ├── package.json
│   └── ...
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
├── README.md
├── .gitignore
├── TEST-RESULTS.txt
├── AI-TEST-RESULTS.txt
└── VERIFICATION.md
```

## Prerequisites

Install the following before running the project:

- Node.js (use a version supported by the project).
- npm.
- MongoDB local installation or MongoDB Atlas account.
- Google Gemini API key (optional for basic functionality; AI features require configuration).

## Local Installation

### 1. Clone the Repository

```bash
git clone https://github.com/koushik1177/CivicConnect-AI.git
cd CivicConnect-AI
```

### 2. Configure the Backend

```bash
cd backend
npm ci
```

Create a `.env` file using the available `.env.example` as a reference.

Configure the required environment variables:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_random_secret
GEMINI_API_KEY=your_gemini_api_key
```

Use the exact variable names required by the backend source code and `.env.example`. Do not commit your real `.env` file.

Start the backend:

```bash
npm run dev
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open the local URL displayed by Next.js in your terminal.

## Testing

### Backend Tests

From the backend directory:

```bash
npm test
```

The complete backend test suite currently has 8 recorded passing tests in `TEST-RESULTS.txt`.

### Focused AI Tests

The focused AI test report in `AI-TEST-RESULTS.txt` contains 5 recorded passing tests.

These are offline tests using mocked responses. They do not establish that live Gemini API integration works.

### Frontend Build

Run:

```bash
cd frontend
npm run build
```

A historical successful build log is available at `frontend/build_log.txt`. A fresh build should be performed to verify the current source code.

## Environment and Security

- Never upload `.env` files, API keys, passwords or database credentials.
- Use a strong JWT secret.
- Keep private complaint images and user-uploaded files out of public Git repositories.
- Restrict department registration and administrative access before public deployment.
- Validate uploaded files and protect private user information.
- Use HTTPS and secure production configuration when deploying.

## Important Limitations

- Gemini-based classification depends on API availability and valid configuration.
- AI classifications and priority suggestions are advisory.
- Live MongoDB and Gemini integration must be tested in the target environment.
- Browser-based end-to-end testing has not been independently verified in this review.
- Dependency security status must be checked using `npm audit`.
- Deployment readiness has not been independently verified.
- Department self-registration is retained for demonstration purposes and should be restricted before public deployment.

## Verification Summary

| Verification | Recorded status |
|---|---|
| Backend offline tests | 8 tests passed |
| Focused AI tests | 5 tests passed |
| Backend syntax checks | Passed in recorded verification |
| Frontend build | Historical successful build log available |
| Live MongoDB integration | Not independently verified |
| Live Gemini integration | Not independently verified |
| Browser end-to-end tests | Not independently verified |
| Dependency security audit | Pending fresh audit |
| Production deployment | Not independently verified |

See `TEST-RESULTS.txt`, `AI-TEST-RESULTS.txt` and `VERIFICATION.md` for additional details.

## Resume Description

**CivicConnect AI – Smart Civic Issue Reporting and Resolution Platform**

Developed a full-stack civic issue management platform using Next.js, React, TypeScript, Node.js, Express and MongoDB. Implemented role-based authentication, location-based complaint reporting, image uploads, community participation, administrative workflows and department-level resolution tracking. Integrated Google Gemini API for AI-assisted image validation and issue classification.

## Future Enhancements

- Improved AI classification and image understanding.
- Advanced location-based duplicate detection.
- Real-time notifications.
- Analytics dashboards for civic authorities.
- Enhanced accessibility and multilingual support.
- Production deployment with stronger security and monitoring.

---

**Project:** CivicConnect AI  
**Repository:** https://github.com/koushik1177/CivicConnect-AI
