## Telemedicine Application
### Introduction
**Purpose:** This test document outlines the testing strategy, test cases, and validation procedures for the Telemedicine Application, ensuring its functionality, performance, and reliability. Our application, built using Android Studio for the frontend, Node.js for the backend, and MySQL on TiDB Cloud for data management, facilitates seamless virtual healthcare services.\
**Summary:** The primary objective of this document is to verify that the application meets its functional requirements.
* Validate user registration and login functionalities for both Patients and Doctors.
* Ensure the Doctors search and filter work properly.
* Validate appointment scheduling.
* Validate communication between patient and doctor to ensure a smooth and error-free user experience.
* Validate patient record management and notification systems

Through structured testing, we aim to identify and resolve any issues before deployment, guaranteeing a robust and scalable solution for telemedicine services.

**Constraints:** Due to resource and time constraints, we are currently unable to complete non-functional requirements testing, such as performance testing.
#
### References
**Functional Requirements:** https://github.com/Tejaswireddyallam/GDPFall2024-Group2/wiki/Functional-Requirements-List-%E2%80%90-Final  \
**Non Functional Requirements:** https://github.com/Tejaswireddyallam/GDPFall2024-Group2/wiki/Non%E2%80%90functional-Requirements-List-(Iteration-2)
#
### Features to be tested
Functional requirements grouped into related features

 **1. User Registration and User Login**
 * Allows new users to create an account in the telemedicine application.
 * Offers users a choice to register as either a patient or a doctor.
 * Depending on the selection, the form fields are dynamically Populated.
 * After successful registration verification email will be sent to registered email.
 * Users are prompted to create a secure password.
 * Login requires registered credentials: email and password.
 * Users can select whether they are logging in as a patient or a doctor.

 **2. Professional Dashboard (Main Home Page)**
* View Search Doctors Tile.
* View Pharmacy Tile.
* View Appointments Tile.
* View Medical Records Tile.
* View Settings and Home Icon.
* View Video call and Chat Icon.

**3. Doctor Search and Appointment Booking**
* Patients can search for doctors based on criteria like name, specialization.
* Patients can browse doctors, view available time slots, and schedule appointments.
* Patients and Doctors have options to cancel or reschedule appointments.
* Doctors have option to accept appointments.
* Doctors manage their schedule through a calendar interface.

**4. Confirmation Emails and Reminders**
* Email will be sent to doctor when patient requests appointment.
* Email will be sent to patient when doctor accepts appointment.
* Email will be sent to patient when doctor cancels appointment/Vice versa.
* Email will be sent to patient when doctor Reschedules appointment/Vice versa.
* Reminder Email will be sent to patient and doctor before 24 hrs of appointment.

**5. Medical Records Storage and Prescription Management**
* Patients can upload previous prescriptions or external reports received from other doctors.
* Patients can view past and recent prescriptions in their account.
* Doctors can upload prescriptions.
* Stores a comprehensive collection of medical data, including lab reports, diagnostic images.
* Patients can access to medical records for medical records Tile.

**6. Real-Time Video and Audio Consultation**
* For both patients and doctors Start button is enabled at the particular time of appointment.
* Once start button is clicked there should be a secure connection between doctor and patient.

**7. Settings Icon and Pharmacy Directory**
* Patients and Doctors can update their profile.
* A logout button allows users to securely exit their account.
* Patients/Doctors can view list of pharmacies.
#
### Features not to be tested
| S.no | Feature| Reason for not Testing|
|------|------------------------|------------------------------------------------------------------|
| 1    | Integration with Third-Party Systems| As third-party integrations are absent, these tests may not be needed.|
| 2    | Scalability Testing| If the application is in the early stages and not expected to have many concurrent users, not need of Scalability testing|
| 3    | Performance Testing |If application is fully developed and there are less users accessing applictaion this testing is not required.|
#
### Approach
**Required Tools**
* MySQL Workbench for database validation.
* JUnit for unit testing.
* Espresso for testing Android UI interactions directly within the app.

**Test Methods**




        
