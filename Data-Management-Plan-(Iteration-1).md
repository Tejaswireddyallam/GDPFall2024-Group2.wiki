## Project Title : Telemedicine Application
### Data Summary
The Telemedicine Application will store and manage the following types of data: <br>

**Patient** <br>
* PatientID (P.K) 
* Name 
* Email 
* Password
* Contact Info 
* Role (Patient or Doctor)
* Address

**Doctor** <br>
* DoctorID (P.K)
* Name
* Email
* Password
* Contact Info
* Role (Patient or Doctor)
* Specialization (for Doctor)
* Qualifications (for Doctor)

**Appointments**<br>
* AppointmentID (P.K)
* PatientID (F.K) (References User)
* DoctorID (F.K) (References User with Role = Doctor)
* Date & Time
* Status (Confirmed, Cancelled, Rescheduled)

**Medical Records**<br>
* RecordID (P.K)
* PatientID (F.K) (References User with Role = Patient)
* DoctorID (F.K) (References User with Role = Doctor)
* Consultation Notes
* Upload File Path (for records, reports, etc.)

**Prescriptions**<br>
* PrescriptionID (PK)
* AppointmentID (FK)
* DoctorID (FK)
* PatientID (FK)
* Medication Details
* Date
* Dosage

**Messages** <br>
* MessageID (P.K)
* SenderID (F.K) (References User)
* ReceiverID (F.K) (References User)
* Content
* Timestamp

**Pharmacy** <br>
* PharmacyID (PK)
* Name
* Location
* Contact Info
<hr>

### ER Diagram

![ER Diagram](https://github.com/user-attachments/assets/d29ec385-06cb-40f4-88d3-4f33ecadcaab)
<hr>


