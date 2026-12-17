# Final maintenance release verification

Changes: paginated Gemini discovery and bounded alternative model retries, local production API default, atomic duplicate vote protection, activity-log access control, department guard, zero-coordinate handling, image preview reset, static image nosniff header, Node 22–24 engine declaration and npm test/admin scripts. Existing UI and photos retained.

Checks: backend syntax checks and eight offline AI tests (mock provider, not live Gemini). Archive comparison verifies original upload bytes and source paths. See TEST-RESULTS.txt.

Blocked: npm registry DNS lookup fails in this environment, so dependencies could not be installed or upgraded. Existing lockfiles are retained (except backend engine metadata); known dependency vulnerabilities are not certified fixed. Frontend compilation, live MongoDB/Gemini, browser flows and deployment remain unverified. The unused email notification module is not wired into the application. Department self-registration remains a demo feature and should be restricted before public deployment. AI severity and repair assessments are advisory, not measured accuracy or proof of repair. Geographic duplicate detection is not semantic matching.

Local acceptance: npm ci and npm audit in both directories; npm test in backend; npm run build in frontend; start both servers with private configuration; test citizen registration, photo upload with and without Gemini, report creation, duplicate voting, admin approval/assignment, department proof upload and resolution, access isolation, and persistence after restart. Rotate previously exposed credentials. Do not publish private complaint images without permission.
