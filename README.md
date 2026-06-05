# PawPulz

A pet care management system with pet owner, doctor, admin, booking, medical record, adoption, lost pet, and store features.

## Repository structure

- `backend/`
  - Express API server
  - MongoDB models and controllers
  - Routes for bookings, doctors, pet owners, pets, medical records, adoption, inventory, suppliers, messages, sales, lost pet notices, and more
  - `server.js` starts the backend
  - `.env` holds sensitive configuration like database URI and port
- `frontend/`
  - React + Vite application
  - UI components for pet owners, doctors, and admin
  - Booking and medical record management pages
  - Uses React Router, socket.io, Firebase, and Ant Design

## Local development

### Backend

1. Open a terminal in `backend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy or create `.env` with values such as:
   ```env
   MONGOOSE_URI="<your-mongodb-uri>"
   PORT="4000"
   SECRET="<your-jwt-secret>"
   ```
4. Start the backend server:
   ```bash
   npm run dev
   ```
5. The backend API runs at:
   - `http://localhost:4000`

### Frontend

1. Open a terminal in `frontend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend app:
   ```bash
   npm run dev
   ```
4. The frontend app runs at:
   - `http://localhost:5173`

## Key local URLs

- React app: `http://localhost:5173`
- Backend API root: `http://localhost:4000`
- Booking endpoint: `POST http://localhost:4000/api/bookings`
- Doctor creation endpoint: `POST http://localhost:4000/api/doctor/createDoctor`
- Available doctors: `GET http://localhost:4000/api/doctor/availableDoctors`
- Owner bookings: `GET http://localhost:4000/api/bookings/getOwner`

## Main workflows

### Book a medical appointment

1. Log in as a pet owner in the frontend app.
2. Open the Pet Owner home page.
3. Fill the booking form under "Book Appointments":
   - Owner contact number
   - Select a pet
   - Pet species and breed
   - Select a doctor
   - Choose date and time
   - Optional description
4. Submit the form.
5. The backend checks for an existing booking at the same doctor and time, then saves the new booking.

### Create a new doctor credential

Use the admin UI or API:

- Admin UI create doctor page: `http://localhost:5173/admin/home/createdoctor`
- API endpoint: `POST http://localhost:4000/api/doctor/createDoctor`

Required fields:
- `name`
- `email`
- `password`
- `contactNo`

The backend validates email, password strength, and contact number.

## Notes

- The project uses JWT authorization for protected routes.
- The pet owner booking form is implemented in `frontend/src/components/PetOwner/Home/Home.jsx`.
- Medical records are managed via `backend/controllers/medicalRecController.js` and the route `POST /api/medicalRec`.

