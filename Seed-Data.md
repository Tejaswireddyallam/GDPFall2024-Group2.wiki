## Telemedicine Application

**1. Access the Database Management System (DBMS) Interface:** Log in to your DBMS using your preferred tool. This could be any interface that enables database interaction, such as a graphical tool like MySQL Workbench or a command-line tool like the MySQL Command Line Client.<br>

**2. Create a New Database:** If you haven’t already set up a database for your application, you may need to do so. Use the appropriate SQL command to create a new database.

```
CREATE DATABASE telemedicine_dummy_database;
```
**3. Select the Target Database:** After creating the database, use the relevant command to switch to it.
```
USE telemedicine_dummy_database;
```
**4. Create Tables:**
```
\\ Creating Patients Table
CREATE TABLE Patients (
    PatientID INTEGER PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    Password VARCHAR(255),
    Role VARCHAR(50),
    ContactInfo VARCHAR(100)
    Address VARCHAR(255),
);

\\ Creating Doctors Table
CREATE TABLE Doctors (
    DoctorID INTEGER PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    Password VARCHAR(255),
    Role VARCHAR(50),
    ContactInfo VARCHAR(100)
    Specialization VARCHAR(100),
    Qualifications TEXT,
    Availability VARCHAR(50),
);

\\Creating Appointments Table
CREATE TABLE Appointments (
    AppointmentID INTEGER PRIMARY KEY,
    PatientID INTEGER,
    DoctorID INTEGER,
    AdminID INTEGER,
    DateTime DATETIME,
    Status VARCHAR(50),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID),
    FOREIGN KEY (AdminID) REFERENCES Administration(AdminID)
);
\\Creating Medical Records Table
CREATE TABLE MedicalRecords (
    RecordID INTEGER PRIMARY KEY,
    PatientID INTEGER,
    DoctorID INTEGER,
    AdminID INTEGER,
    ConsultationNotes TEXT,
    UploadFilePath VARCHAR(255),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID),
    FOREIGN KEY (AdminID) REFERENCES Administration(AdminID)
);
\\Creating Prescriptions Table
CREATE TABLE Prescriptions (
    PrescriptionID INTEGER PRIMARY KEY,
    DoctorID INTEGER,
    PatientID INTEGER,
    AppointmentID INTEGER,
    AdminID INTEGER,
    MedicationDetails TEXT,
    Date DATE,
    Dosage VARCHAR(100),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID),
    FOREIGN KEY (AppointmentID) REFERENCES Appointments(AppointmentID),
    FOREIGN KEY (AdminID) REFERENCES Administration(AdminID)
   );
\\Creating Messages Table
CREATE TABLE Messages (
    MessageID INTEGER PRIMARY KEY,
    DoctorID INTEGER,
    PatientID INTEGER,
    AdminID INTEGER,
    Content TEXT,
    Timestamp DATETIME,
   FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID),
    FOREIGN KEY (AdminID) REFERENCES Administration(AdminID)
);
\\Creating Notifications Table
CREATE TABLE Notifications (
    NotificationID INTEGER PRIMARY KEY,
    PatientID INTEGER,
    DoctorID INTEGER,
    AdminID INTEGER,
    Content TEXT,
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID),
    FOREIGN KEY (AdminID) REFERENCES Administration(AdminID)
);
\\Creating Pharmacy Table
CREATE TABLE Pharmacy (
    PharmacyID INTEGER PRIMARY KEY,
    Name VARCHAR(100),
    Location VARCHAR(255),
    ContactInfo VARCHAR(100)
);
\\Creating Administration Table
CREATE TABLE Administration (
    AdminID INTEGER PRIMARY KEY,
    Name VARCHAR(100),
    ContactInfo VARCHAR(100)
);
\\Creating Activity Log Table
CREATE TABLE ActivityLog (
    LogID INTEGER PRIMARY KEY,
    PatientID INTEGER,
    DoctorID INTEGER,
    AdminID INTEGER,
    LogDatetime DATETIME,
    Description TEXT,
    Status VARCHAR(50),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID),
    FOREIGN KEY (AdminID) REFERENCES Administration(AdminID)
);
```






