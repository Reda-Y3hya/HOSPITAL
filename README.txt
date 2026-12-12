# SmartCare Hospital Management System

## Run
1. Extract the ZIP file.
2. Open `index.html` in a modern browser (Chrome or Edge).
3. Login with:
   - Email: `admin@smartcare.com`
   - Password: `123456`

## Included
- Login screen and dashboard
- Patient registration, search, edit, and delete
- Doctors directory (3 doctors)
- Appointment creation, editing, and deletion
- Room availability view
- CSP-based appointment scheduling with doctor/room conflict checks and working-hour constraints
- Browser localStorage persistence

## Important limitation
This is a front-end prototype. Records are stored in the current browser using localStorage; they are not shared between devices and there is no server-side database or secure authentication. Do not enter real patient information. If the course requires a backend/database, the next step is to connect this interface to Flask + SQLite (or Firebase) and move authentication and validation to the server.
