# Civic Issue Reporting System

A full-stack civic engagement platform connecting citizens, municipal departments and administrators to report, review and resolve local infrastructure problems.

## Features

- Citizen registration and JWT-based login, with password hashing and role-based API authorization.
- Report road, water, electricity, sanitation, park and other issues with photographs and location details.
- Gemini-assisted image validation (requires an API key).
- Community issue discovery, voting and confirmations.
- Administrator dashboard for review, rejection, assignment and activity tracking.
- Department dashboard for issue management, progress updates and completion evidence.
- Persistent MongoDB records and local image storage.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS, Zustand, Axios |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB / MongoDB Atlas |
| Authentication | JWT, bcryptjs |
| Maps and media | Leaflet, Multer |
| Image validation | Google Gemini API |

## Architecture

```text
Citizen / Administrator / Department
                 |
         Next.js frontend
                 | REST + JWT
          Express backend
          /      |       \
      MongoDB  Uploads   Gemini API
```

## Local setup (macOS / Windows)

Install Node.js 22 or 24, npm and either MongoDB Community Server or create a MongoDB Atlas database. Extract the project and open its root folder in VS Code.

### 1. Configure backend

Open `backend/.env.example`, copy it to `backend/.env`, and set `MONGO_URI` to your actual connection string. For Atlas, create a database user and allow your IP in Network Access. URL-encode special characters in the database password. Keep the database name consistent to retain accounts across restarts.

Generate a JWT secret with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` and paste the output into `JWT_SECRET`. Set `GEMINI_API_KEY` and a model available to your account for AI image validation. Never commit `.env`.

```bash
cd backend
npm ci
npm run dev
```

API: http://localhost:5000/api/health

### 2. Configure frontend

In a second terminal, from the project root, copy `frontend/.env.example` to `frontend/.env.local` (this also overrides the existing deployment URL for local production builds).

```bash
cd frontend
npm ci
npm run dev
```

Open http://localhost:3000. Keep both terminals running.

### 3. Create accounts

Register citizen and department accounts through the existing UI. To create an administrator, temporarily add `ADMIN_EMAIL` and `ADMIN_PASSWORD` (at least 12 characters) to `backend/.env`, then run `node scripts/create-admin.js` from the backend directory. Remove the temporary password afterward. Existing accounts are not overwritten. Department self-registration is retained for demonstrations; restrict it to authorized staff before public deployment.

## Demonstration workflow

1. Register a citizen and submit an issue with a category, location and photo.
2. Sign in as an administrator, review the issue and assign it to the relevant department.
3. Sign in as a department user and update progress, upload completion proof and resolve the issue.
4. Check the citizen dashboard and confirm that data persists after restarting the application.

## API overview

| Prefix | Purpose |
| --- | --- |
| `/api/auth` | Registration, login, profile and password changes |
| `/api/issues` | Reports, nearby issues, voting and image validation |
| `/api/confirmations` | Community confirmations |
| `/api/admin` | Administrative review, assignment and statistics |
| `/api/department` | Department issues, status, proof and statistics |
| `/api/health` | API health check |

## Verification and deployment

Run `npm run lint` and `npm run build` in `frontend` after installing dependencies. See `VERIFICATION.md` for the actual checks performed on this release and the remaining manual tests. For deployment, configure the frontend API URL and backend allowed frontend origin, use HTTPS, and provision persistent storage for uploads. MongoDB stores records, not the image bytes. The included historical uploads are retained from the original archive; review them before publishing publicly.

## Troubleshooting

- **MONGO_URI is not set:** ensure the file is named `backend/.env`, not `.env.txt`.
- **MongoDB connection error:** verify the connection string, database user and Atlas network access, or start the local MongoDB service.
- **Login fails:** check that the backend is running and using the same database as registration.
- **AI validation fails:** verify Gemini API key, model access and quota. The app does not fabricate successful validation.
- **CORS error:** use the configured frontend origin and restart the backend after editing `.env`.

## Resume description

Developed a full-stack civic issue reporting platform using Next.js, Express and MongoDB, integrating role-based authentication, location-aware reporting, image validation and department-based resolution workflows.

## CivicConnect AI upgrade

The existing dashboards and MongoDB schema remain compatible. Configure `GEMINI_API_KEY` privately in `backend/.env` and optionally `GEMINI_MODEL` (default `gemini-2.5-flash`). If the configured model returns 404, the service attempts discovery of another listed Flash model. If AI is unavailable, citizens can explicitly continue for manual review; reports are not automatically approved. AI suggests category, title, description and priority; users can edit details and priority. Category maps to the existing department. Nearby open issues are ranked by geographic distance (not semantic AI matching). Department proof upload compares the first original and first new image, saving an advisory assessment; humans remain responsible for resolution. No accuracy or authenticity guarantee is implied. Images are sent to Gemini when configured.

### Verification
Run `node --test backend/tests/civicAI.test.js` from the project root. Five unit tests passed, including mocked model discovery. See AI-TEST-RESULTS.txt. Backend syntax checks passed. Live Gemini, MongoDB, frontend build, dependency security and browser end-to-end tests were not verified in this environment. Historical resolution-time prediction and semantic duplicate matching are not implemented. No real-image evaluation has been performed.

### Local setup
Copy your existing private backend `.env` into this version (rotate exposed credentials first). Preserve your existing uploads directory if you need images from your existing database. In separate terminals from the project root run `cd backend && npm ci && npm run dev` and `cd frontend && npm ci && npm run dev`. Copy frontend `.env.example` to `.env.local` if needed. Open http://localhost:3000. Test reporting with and without Gemini, nearby matches, admin approval, department proof upload and resolution.

### Final maintenance release

Run `npm test` in backend for offline AI tests. Model discovery follows pagination and tries up to three alternative Flash models for unavailable-model responses. Provider failures still require manual review. The frontend defaults to the local API even in a local production build; set NEXT_PUBLIC_API_URL explicitly for deployment. Department self-registration is retained for compatibility with the original demo; restrict it to trusted provisioning before public deployment. Run `npm audit` in both folders and review upgrades before deployment.
