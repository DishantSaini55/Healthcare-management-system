# Healthcare Management System

A web-based Healthcare Management System that streamlines healthcare access for patients and doctors. The platform allows users to book appointments, register as doctors or patients, book lab tests, manage prescriptions, and check organ and blood unit availability.

## Features

- **Patient Registration & Login**: Patients can register and log in to access their dashboard, book appointments, and view their profile.
- **Doctor Registration & Login**: Doctors can register, log in, and manage their availability.
- **Book Appointments**: Patients can search for doctors by specialization, day, and time, and book appointments.
- **Lab Test Booking**: Patients can book lab tests and view available tests.
- **Find Organ & Blood Locations**: Users can check the availability of organs and blood units at different locations.
- **Responsive UI**: Modern, user-friendly interface with separate dashboards for patients and doctors.

## Project Structure

- `main.html` - Main landing page
- `PatReg.html` - Patient registration page
- `patient_login.php` - Patient login handler
- `patient_dashboard.php` - Patient dashboard
- `pat_profile.php` - Patient profile page
- `RegDoc.html` - Doctor registration page
- `verify_Doclogin.php` - Doctor login handler
- `DocDash.php` - Doctor dashboard
- `BookApp.html` - Book doctor appointments
- `book_appointment.php` - Appointment booking backend
- `lab_test_booking.html` - Book lab tests
- `book_lab_test.php` - Lab test booking backend
- `find_locations.html` - Find organ and blood locations
- `fetch_locations.php`, `fetch_types.php` - Backend for organ/blood locations
- `styles.css`, `styles1.css`, `style2.css`, `homepage.css`, `pat_profile.css` - CSS files for styling

## Database

- **Database Name:** `HCMS2`
- MySQL is used as the database backend.
- Update your MySQL credentials in the PHP files as needed.

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   ```
2. **Set up the database:**
   - Create a MySQL database named `HCMS2`.
   - Import the required tables and data (see below for a sample schema).
3. **Configure credentials:**
   - Update the MySQL username and password in the PHP files if needed (default: `root`/`password`).
4. **Run the application:**
   - Place the project folder in your web server's root directory (e.g., `htdocs` for XAMPP).
   - Access `main.html` or `index.html` via your browser.


## Usage

- Register as a patient or doctor.
- Log in to your respective dashboard.
- Book appointments or lab tests.
- Check organ and blood unit availability.

