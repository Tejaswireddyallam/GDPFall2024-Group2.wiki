## Telemedicine Application
## Last updated: 03/10/2025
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
**Project Charter:** https://github.com/Tejaswireddyallam/GDPFall2024-Group2/wiki/Project-Charter-(Iteration-1)

**Functional Requirements:** https://github.com/Tejaswireddyallam/GDPFall2024-Group2/wiki/Functional-Requirements-List-%E2%80%90-Final 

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

| Feature description | List of functional requirements|
|------|------------------------|
| User Registration and User Login | FR 1.1, FR 1.2, FR 1.3, FR 1.4, FR 1.5, FR 1.6, FR 1.7 |
| Professional Dashboard (Main Home Page)    | FR 2.1, FR 2.2|
| Doctor Search and Appointment Booking | FR 3.1, FR 3.2, FR 3.3, FR 3.4 ,FR 3.5|
| Confirmation Emails and Reminders | FR 4.1, FR 4.2, FR 4.3, FR 4.4, FR 4.5 |
| Medical Records Storage and Prescription Management | FR 5.1, FR 5.2, FR 5.3, FR 5.4, FR 5.5,FR 5.6 |
| Real-Time Video and Audio Consultation    | FR 6.1, FR 6.2|
| Settings Icon and Pharmacy Directory | FR 7.1, FR 7.2, FR 7.3, FR 7.4, FR 7.5 |

#
### Features not to be tested
| Feature description| List of functional requirements| Rationale|
|------------------------|------------------------------------------------------------------|----------|
| Doctor’s specialty and qualification validation|FR 3.5 |The system can allow doctors to update their qualifications and specialties, but it cannot automatically verify if the entered details are genuine and certified.|
|Secure storage of medical records|FR 5.6|Security testing for medical records involves penetration testing and compliance validation (e.g., HIPAA), which requires specialized security tools and expertise.|
|Pharmacy list accuracy|FR 7.5|While the system can display a list of pharmacies, verifying the accuracy and real-time availability of listed pharmacies requires external validation from third-party data sources.|
| Performance Testing |Performance|If application is fully developed and there are less users accessing application this testing is not required.|
#
### Approach
**Tools**
* MySQL Workbench for database validation.
* JUnit for unit testing.
* Espresso for testing Android UI interactions directly within the app.

**Methods**
* Unit Testing
* Testing Android UI interactions(UI Testing)
* Black Box Testing
#
### Test Deliverables
**1. User Registration and User Login**

| Requirement | Test Case Description                                      | Test Type | Person Responsible | Completed    | Test Case Sheet |
|-------------|------------------------------------------------------------|-----------|--------------------|--------------|-----------------|
| FR 1.1      | Test the signup functionality for patient with valid data   | Unit      | Tejaswi Allam      | March 7th 2025 | [TestCaseFR1.1.xlsx](https://github.com/user-attachments/files/19169660/TestCaseFR1.1.xlsx) |
| FR 1.2      | Test the signup functionality for doctor with valid data    | Unit      | Tejaswi Allam      | March 7th 2025 | [TestCaseFR1.2.xlsx](https://github.com/user-attachments/files/19169664/TestCaseFR1.2.xlsx) |
| FR 1.3      | Test the signup functionality without valid data            | Unit      | Tejaswi Allam      | March 9th 2025 | [TestCaseFR1.3.xlsx](https://github.com/user-attachments/files/19169666/TestCaseFR1.3.xlsx) |
| FR 1.4      | Test Verification email upon signup                         | Unit      | Tejaswi Allam      | March 9th 2025 | [TestCaseFR1.4.xlsx](https://github.com/user-attachments/files/19169667/TestCaseFR1.4.xlsx) |
| FR 1.5      | Test Login functionality using patient credentials          | Unit      | Tejaswi Allam      | March 14th 2025 | [TestCaseFR1.5.xlsx](https://github.com/user-attachments/files/19169671/TestCaseFR1.5.xlsx) |
| FR 1.6      | Test Login functionality using doctor credentials           | Unit      | Tejaswi Allam      | March 14th 2025 | [TestCaseFR1.6.xlsx](https://github.com/user-attachments/files/19169673/TestCaseFR1.6.xlsx) |
| FR 1.7      | Test the login functionality for doctor with invalid data   | Unit      | Tejaswi Allam      | March 14th 2025 | [TestCaseFR1.7.xlsx](https://github.com/user-attachments/files/19169675/TestCaseFR1.7.xlsx) |


**2. Professional Dashboard (Main Home Page)**

| Requirement | Test Case Description                         | Test Type | Person Responsible  | Completed    | Test Case Sheet |
|-------------|-----------------------------------------------|-----------|---------------------|--------------|-----------------|
| FR 2.1      | Test main home page functionality for doctor  | Unit      | Tirumala Arikatla   | March 31st 2025 | [TestCaseF2.1.xlsx](https://github.com/user-attachments/files/19169743/TestCaseF2.1.xlsx) |
| FR 2.2      | Test main home page functionality for patient | Unit      | Tirumala Arikatla   | March 31st 2025 | [TestCaseF2.2.xlsx](https://github.com/user-attachments/files/19169745/TestCaseF2.2.xlsx) |


**3. Doctor Search and Appointment Booking**

| Requirement | Test Case Description                                          | Test Type | Person Responsible      | Completed       | Test Case Sheet |
|-------------|----------------------------------------------------------------|-----------|-------------------------|-----------------|-----------------|
| FR 3.1      | Test the doctor search functionality for patient               | Unit      | Nikitha Sri Garapati    | March 7th 2025  | [TestCaseF3.1.xlsx](https://github.com/user-attachments/files/19169774/TestCaseF3.1.xlsx) |
| FR 3.2      | Test the book appointment functionality for patient            | Unit      | Nikitha Sri Garapati    | March 7th 2025  | [TestCaseF3.2.xlsx](https://github.com/user-attachments/files/19169776/TestCaseF3.2.xlsx) |
| FR 3.3      | Test the cancel and reschedule appointment functionality for patient | Unit      | Nikitha Sri Garapati    | March 31st 2025 | [TestCaseF3.3.xlsx](https://github.com/user-attachments/files/19169778/TestCaseF3.3.xlsx) |
| FR 3.4      | Test the cancel and reschedule appointment functionality for doctor  | Unit      | Nikitha Sri Garapati    | March 7th 2025  | [TestCaseF3.4.xlsx](https://github.com/user-attachments/files/19169779/TestCaseF3.4.xlsx) |


**4. Confirmation Emails and Reminders**
| Requirement | Test Case Description                                                      | Test Type | Person Responsible | Completed    | Test Case Sheet |
|-------------|----------------------------------------------------------------------------|-----------|--------------------|--------------|-----------------|
| FR 4.1      | To verify that an email is sent to the doctor when a patient requests an appointment. | Unit      | Keerthi Kamidi     | March 7th 2025 | [TestCase(FR 4.1).xlsx](https://github.com/user-attachments/files/19169793/TestCase.FR.4.1.xlsx) |
| FR 4.2      | Verify that an email is sent to the patient when a doctor accepts the appointment request. | Unit      | Keerthi Kamidi     | March 7th 2025 | [TestCase(FR 4.2).xlsx](https://github.com/user-attachments/files/19169799/TestCase.FR.4.2.xlsx) |
| FR 4.3      | Verify that an email is sent to the patient when the doctor cancels an appointment. | Unit      | Keerthi Kamidi     | March 16th 2025 | [TestCase(FR 4.3).xlsx](https://github.com/user-attachments/files/19169802/TestCase.FR.4.3.xlsx) |
| FR 4.4      | Verify that an email is sent to the patient when the doctor reschedules an appointment. | Unit      | Keerthi Kamidi     | March 16th 2025 | [TestCase(FR 4.4).xlsx](https://github.com/user-attachments/files/19169806/TestCase.FR.4.4.xlsx) |
| FR 4.5      | Verify that a reminder email is sent to both the patient and doctor 24 hours before the appointment. | Unit      | Keerthi Kamidi     | March 16th 2025 | [TestCase(FR 4.5).xlsx](https://github.com/user-attachments/files/19169810/TestCase.FR.4.5.xlsx) |


**5. Medical Records Storage and Prescription Management**

| Requirement | Test Case Description                         | Test Type       | Person Responsible | Completed |Test Case Sheet |
|------------|---------------------------------------------|----------------|--------------------|-----------|-----------------|
| FR 5.1    |Test Upload medical reports and prescriptions from Patient Profile| Unit|  Asha Noorbasha |March 30th 2025 |[TestCase(FR 5.1).xlsx](https://github.com/user-attachments/files/19169827/TestCase.FR.5.1.xlsx)|
| FR 5.2    |Verify that patients can view their past and recent prescriptions. | Unit|  Asha Noorbasha |March 30th 2025 |[TestCase(FR5.2).xlsx](https://github.com/user-attachments/files/19169830/TestCase.FR5.2.xlsx)|
| FR 5.3    |Verify that doctors can upload prescriptions for patients.  | Unit|  Asha Noorbasha |March 30th 2025 |[TestCase(FR5.3).xlsx](https://github.com/user-attachments/files/19169832/TestCase.FR5.3.xlsx)|
| FR 5.4    | Verify that the system stores medical data including lab reports and diagnostic images.| Unit|  Asha Noorbasha |March 30th 2025 |[TestCase(FR5.4).xlsx](https://github.com/user-attachments/files/19169841/TestCase.FR5.4.xlsx)|
| FR 5.5    | Verify that patients can access their medical records using the medical records.| Unit|  Asha Noorbasha |March 30th 2025 |[TestCase(FR5.5).xlsx](https://github.com/user-attachments/files/19169842/TestCase.FR5.5.xlsx)|


**6. Real-Time Video and Audio Consultation**

| Requirement | Test Case Description                                      | Test Type | Person Responsible  | Completed      | Test Case Sheet |
|-------------|------------------------------------------------------------|-----------|---------------------|----------------|-----------------|
| FR 6.1      | Test real-time audio and video consultation for patient    | Unit      | Tirumala Arikatla   | April 6th 2025 | [TestCaseF6.1.xlsx](https://github.com/user-attachments/files/19169752/TestCaseF6.1.xlsx) |
| FR 6.2      | Test real-time audio and video consultation for doctor     | Unit      | Tirumala Arikatla   | April 6th 2025 | [TestCaseF6.2.xlsx](https://github.com/user-attachments/files/19169755/TestCaseF6.2.xlsx) |


**7. Settings Icon and Pharmacy Directory**

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed    | Test Case Sheet |
|-------------|-----------------------------------------------------|-----------|--------------------|--------------|-----------------|
| FR 7.1      | Test Update profile functionality for patients      | Unit      | Tejaswi Allam      | March 14th 2025 | [TestCaseFR7.1.xlsx](https://github.com/user-attachments/files/19169689/TestCaseFR7.1.xlsx) |
| FR 7.2      | Test Update profile functionality for doctors       | Unit      | Tejaswi Allam      | March 14th 2025 | [TestCaseFR7.2.xlsx](https://github.com/user-attachments/files/19169702/TestCaseFR7.2.xlsx) |
| FR 7.3      | Test Logout Functionality                           | Unit      | Tejaswi Allam      | March 31st 2025 | [TestCaseFR7.3.xlsx](https://github.com/user-attachments/files/19169704/TestCaseFR7.3.xlsx) |
| FR 7.4      | Test List of pharmacies from patient profile        | Unit      | Tejaswi Allam      | March 31st 2025 | [TestCaseFR7.4.xlsx](https://github.com/user-attachments/files/19169705/TestCaseFR7.4.xlsx) |






        
