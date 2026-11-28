# MediCare Health Alliances — Frontend

A responsive React + Vite patient portal with working navigation and demo interactions for:
- Login and registration
- Dashboard overview
- Doctor search and filters
- Appointment booking with doctor/date/time-slot conflict prevention
- Appointment list, cancellation and invoice creation
- Billing history, demo payment status, and invoice text download
- Role-based workspaces for Admin, Doctor, Patient, Receptionist, and Billing Staff
- Admin dashboard: doctor management, patient list, and all appointments
- Doctor dashboard: patient appointments and editable availability time slots
- Receptionist desk: book appointments on behalf of a patient using patient name/email
- Billing Staff dashboard: view invoices, mark demo payments, and download invoices
- Schedule manager with add/remove doctor entries
- JWT bearer token handling for backend requests

## Run on Windows

1. Install Node.js LTS from the official Node.js website if it is not installed.
2. Extract this ZIP to a simple folder, for example `C:\\MediCare-Frontend`.
3. Open that folder in VS Code.
4. In VS Code select **Terminal → New Terminal**.
5. Run:
   ```bash
   npm install
   npm run dev
   ```
6. Open the local URL Vite prints, usually `http://localhost:5173`.

## Demo login

Use these credentials for the local demo:
- Email: `demo@medicare.com`
- Password: `medicare123`

On the login page, select the role you want to test: **Patient, Admin, Doctor, Receptionist, or Billing Staff**. The role selector is for demo testing only. New registrations create Patient accounts. All roles use the same demo credentials, and role permissions are frontend-only in demo mode; real deployments must enforce roles and permissions in the backend.

Demo mode is enabled by default. Data is stored in your browser localStorage, so the UI is usable without backend services. Registering creates a local demo account. To reset demo data, open browser developer tools → Application → Local Storage and clear the entries beginning `mc_` plus `medicare_token`, then refresh.

## Connect to your Spring Boot microservices

1. Copy `.env.example` to `.env`.
2. Set `VITE_DEMO_MODE=false`.
3. Set `VITE_API_BASE_URL` to your API Gateway URL, for example `http://localhost:8080`.
4. Restart `npm run dev` after changing `.env`.

The API helper sends `Authorization: Bearer <token>` after login. The backend must permit the frontend origin in CORS and expose routes matching the paths in `src/services/api.js`. Adapt `endpoints` and request payloads to the actual controller routes and response shapes in your backend. Example assumed routes are:
- `POST /auth/login` → `{ "token": "...", "user": { "name": "...", "email": "..." } }`
- `POST /auth/register`
- `GET /doctors`
- `POST /appointments`
- Billing endpoints should be added to `src/services/api.js` and wired into `Billing` when your backend route shape is known.

**Important:** The demo mode is not real authentication, does not connect to Eureka, and does not process real payments. JWT verification, service discovery, load balancing, appointment persistence, billing calculations and security must be implemented in the Spring Boot backend/API Gateway. Do not use demo data for real patient information.

## Role-based account flow (demo mode)
- Open **Create account** and choose a role (Patient, Admin, Doctor, Receptionist, or Billing Staff).
- After registration, you are returned to **Sign in**; use the same email, password, and role.
- Unknown email, incorrect password, or wrong role displays a specific error.
- Every successful login asks for a 6-digit demo verification code shown on the verification screen.
- Demo accounts and records are stored in this browser's localStorage. Clearing browser storage removes them.
- This is a frontend demonstration. For a real deployment, enforce roles and permissions in the Spring Boot backend; do not allow users to self-assign Admin or other privileged roles. Send OTPs from a trusted backend over email/SMS rather than exposing the code in the UI.
"# medicare-frontend" 
"# medicare-frontend" 
