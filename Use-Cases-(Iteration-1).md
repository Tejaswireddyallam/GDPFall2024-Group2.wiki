## Project Title : Telemedicine Application

### Use Case 1 : User Login
**Actor:** Patient, Doctor <br>
**Goal:** To access the telemedicine application securely using registered credentials.<br>
**Preconditions:** The user must have a registered account.<br>
**Input:**<br>
* Email address
* Password <br>

**Input Interactions:**
* Enter email address and password into the login fields.
* Click the "Login" button.<br>

**Expected Output:**
* Successful login redirects the user to the Professional Dashboard.
* Failed login displays an error message and prompts for correct credentials or account recovery. 
<hr>

### Use Case 2: New User Registration
**Actor:** New User<br>
**Goal:** To create a new account in the application, either as a patient or a doctor.<br>
**Preconditions:** None (new user).<br>
**Input:**
* User type (Patient or Doctor)
* Relevant personal or professional information<br>

**Input Interactions:**
* Enter required details based on the selected user type.
* Click the "Sign Up" button to submit the information.<br>

**Expected Output:**
* New account is created, and the user is directed to the login page.
<hr>

### Use Case 3: Search Doctor
**Actor:** Patient<br>
**Goal:**  To find doctors based on specific criteria.<br>
**Preconditions:** User must be logged in.<br>
**Input:**
* Search criteria (name, specialization, location, language)<br>

**Input Interactions:**
* Enter search criteria.
* Click "Search" button.<br>

**Expected Output:**
* ist of doctors matching the search criteria is displayed.
<hr>

### Use Case 4: Appointment Scheduling
**Actor:** Patient<br>
**Goal:** To book an appointment with a selected doctor.<br>
**Preconditions:** The user must be logged in and have access to a list of available doctors.<br>
**Input:**
* Selected doctor
* Preferred date and time<br>

**Input Interactions:**
* Search for and select a doctor.
* Choose a suitable time slot.
* Confirm the appointment.<br>

**Expected Output:**
* Appointment is successfully booked, and confirmation(Notification)is sent to both the patient and the doctor.
<hr>

### Use Case 5: Appointment Reminders
**Actor:** Patient,Doctor<br>
**Goal:** To ensure that both patients and doctors are reminded of their upcoming appointments so they can prepare and attend on time.<br>
**Preconditions:** The user must be logged in and have access to a list of available doctors.<br>
**Input:**
* The user (either patient or doctor) must have a scheduled appointment in the system.
* The user's profile must include valid contact information (e.g., email or phone number) for sending notifications.
* The user must have enabled appointment reminders in their notification preferences.<br>


**Input Interactions:**
* The system sends reminders via email, SMS, or in-app notifications based on the user’s preferred communication method.
* The reminder message contains details like the appointment time, date, doctor’s name, and type of consultation (video, in-person).
* Similar reminders are sent, including the patient’s name, appointment details, and any pre-session notes.<br>

**Expected Output:**
* The patient receives a reminder via their chosen communication channel (email, SMS, in-app).
* The reminder includes essential details such as doctor’s name, time, type of consultation, and any necessary preparations (e.g., documents to have ready).
* The doctor receives reminders with patient details, the appointment schedule.
<hr>

### Use Case 6: Video Consultation
**Actor:** Patient, Doctor<br>
**Goal:** To conduct a real-time video consultation.<br>
**Preconditions:** An appointment must be scheduled.<br>
**Input:**
* Click "Join Call" button for the scheduled appointment<br>

**Input Interactions:**
* Access the video consultation interface.
* Start or join the call.<br>

**Expected Output:**
* Video and audio communication is enabled for the consultation.
<hr>

### Use Case 7: Prescription Management
**Actor:** Doctor, Patient<br>
**Goal:** To generate, view, and manage prescriptions.<br>
**Preconditions:** The doctor must have conducted a consultation.<br>
**Input:**
* Prescription details<br>

**Input Interactions:**
* Doctor creates and sends the prescription.
* Patient views or downloads the prescription.<br>

**Expected Output:**
* Digital prescription is created and available for the patient to view, download, or share with pharmacies.
<hr>

### Use Case 8: Medical Records Management
**Actor:** Patient, Doctor<br>
**Goal:** To securely store, access, and manage medical records.<br>
**Preconditions:** Users must have medical records to manage.<br>
**Input:**
* Upload or view medical records<br>

**Input Interactions:**
* Upload new records or access existing ones.
* View and manage records.<br>

**Expected Output:**
* Medical records are updated and accessible as needed, improving continuity of care.
<hr>

### Use Case 8: Secure Messaging for Consultations
**Actor:** Patient, Doctor<br>
**Goal:** Enable secure, encrypted messaging for consultations and follow-up questions between patients and doctors.<br>
**Preconditions:** Both patient and doctor have active accounts. The secure messaging feature is enabled.<br>
**Input:**
* Patient initiates a message related to a past consultation or follow-up question.
* Doctor responds with advice, clarification, or requests for further consultation.
* System encrypts all messages and sends notifications of new messages.<br>

**Input Interactions:**
* Patient accesses the messaging feature from the dashboard, attaches relevant records, and sends the message.
* Doctor receives notifications, reviews the message, and replies through the platform.<br>

**Expected Output:**
* Patient: Receives secure feedback or clarifications from the doctor.
* Doctor: Provides follow-up care, monitors progress, and advises further steps if needed.






