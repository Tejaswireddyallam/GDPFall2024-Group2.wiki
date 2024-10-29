## Project Title : Telemedicine Application
### Data Summary
The Telemedicine Application will store and manage the following types of data: <br>

**Patient** <br>
* PatientID (P.K) 
* Name 
* Email 
* Password
* Contact Info 
* Role (Patient)
* Address

**Doctor** <br>
* DoctorID (P.K)
* Name
* Email
* Password
* Contact Info
* Availability
* Role (Doctor)
* Specialization 
* Qualifications 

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
* PrescriptionID (P.K)
* DoctorID (F.K)
* PatientID (F.K)
* AppointmentID (F.K)
* Medication Details
* Date
* Dosage

**Messages** <br>
* MessageID (P.K)
* DoctorID (F.K) (References User)
* PatientID (F.K) (References User)
* Content
* Timestamp

**Notifications** <br>
* NotificationID (P.K)
* PatientID (F.K)
* DoctorID (F.K)
* Content

**Pharmacy** <br>
* PharmacyID (P.K)
* Name
* Location
* Contact Info

**Administration** <br>
* AdminID (P.K)
* NotificationID (F.K)
* MessageID (F.K)
* PrescriptionID (F.K)
* RecordID (F.K)
* AppointmentID (F.K)
* Name
* Contact Info

**Activity Log** <br>
* LogID(P.K)
* PatientID (F.K)
* DoctorID (F.K)
* AdminID (F.K)
* Log Datetime
* Description
* Status

<hr>