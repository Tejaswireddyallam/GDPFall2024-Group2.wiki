## Telemedicine Application - 04/07/2025
### Functional requirements grouped into related features
* User Registration and User Login
* Professional Dashboard (Main Home Page)
* Doctor Search and Appointment Booking
* Confirmation Emails and Reminders
* Medical Records Storage and Prescription Management
* Real-Time Video and Audio Consultation
* Settings Icon and Pharmacy Directory
#
### Completed(Completely tested and working)
| Requirement | Description                                         | Test Type            | Test Source |
|-------------|-----------------------------------------------------|----------------------|-------------|
| FR 1.1      | Test the signup functionality for patient with valid data | Unit Testing        | [TestcaseFR1.1](https://github.com/Tejaswireddyallam/GDPFall2024-Group2/blob/main/Telemedicine/app/src/test/java/com/example/telemedicine/SignupActivityTest.java)            |
| FR 1.3      | Test the signup functionality without valid data(without email)    | Unit Testing         |             |
| FR 1.4      | Test Verification email upon signup                 | Automated UI testing |             |
| FR 1.5      | Test Login functionality using patient credentials  | Unit Testing         |             |
| FR 1.7     | Test the login functionality for doctor with invalid data  | Unit Testing         |             |
| FR 2.1     | Test main home page functionality for doctor  | Unit Testing         |             |
| FR 3.1     | Test the doctor search functionality for patient  | Unit Testing         |             |
| FR 3.2     | Test the book appointment functionality for patient  | Unit Testing         |             |
| FR 3.3     | Test the reschedule appointment functionality for patient  | Unit Testing         |             |
| FR 5.1     | Test Upload  and prescriptions from Patient Profile  | Unit Testing         |             |
| FR 5.3    | Verify that doctors can upload prescriptions for patients.  | Unit Testing         |             |
| FR 7.1    | Test Update profile functionality for patients  | Unit Testing         |             |
| FR 7.2    | Test Update profile functionality for Doctors  | Unit Testing         |             |
| FR 7.4    | Test List of pharmacies from patient profile  | Unit Testing         |             |


### Completed(Has tests but needs more tests or fixes)
| Requirement | Description                                         | Test Type            | Test Source |
|-------------|-----------------------------------------------------|----------------------|-------------|
| FR 2.2      | Test main home page functionality for patient    | Unit Testing         |             |
| FR 1.2      | Test the signup functionality for doctor with valid data   | Unit Testing         |             |
| FR 1.6     | Test the login functionality for doctor with invalid data  | Unit Testing         |             |

### Completed(Untestable)
| Requirement | Description                                         |
|-------------|-----------------------------------------------------|
| FR 4.2      | Verify that an email is sent to the patient when a doctor accepts the appointment request.    | 
| FR 5.2      | Verify that patients can view their past and recent prescriptions.    | 
| FR 5.4      | Verify that the system stores medical data including lab reports and diagnostic images.    | 
| FR 6.1     | Test real time audio and video consultation for patient    | 
| FR 7.3      | Test Logout Functionality.    | 

### Completed(Untested)


### Uncompleted

