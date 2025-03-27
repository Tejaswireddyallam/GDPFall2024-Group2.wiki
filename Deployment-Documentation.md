## Telemedicine Application - Group 2
The application mainly aims to enhance telemedicine efficiency by integrating consultations, prescriptions, and medical records into a unified application, improving access, management, and security.
### Group Members
* Tejaswi Allam
* Keerthi Kamidi
* Nikitha Sri Garapati
* Asha Noorbasha
* Tirumala Arikatla
#
## Requirements for deploying your code 
## Telemedicine Backend Deployment Requirements

To successfully deploy the Telemedicine backend application, the following components are required:

### 1. Server Environment
A suitable server or cloud hosting service is essential for deployment. Options include:
- VPS services such as **DigitalOcean Droplets**.
- Cloud platforms like **AWS, Google Cloud, Render, or Railway**.

### 2. Node.js and npm
- The backend of the Telemedicine application relies on **Node.js**.
- **npm** (Node Package Manager) is required to manage dependencies and install necessary packages.

### 3. Database
- **MySQL** serves as the primary database for storing crucial data, including:
  - Patient and doctor details.
  - Appointments and other medical records.

### 4. File Storage
- **Google Firebase** is used to store and serve:
  - Medical records.
  - Doctor prescriptions.
- This ensures **fast loading times** and an enhanced user experience.

### 5. Email Service
- **Google SMTP** is utilized for managing email notifications.
- Requires setting up **Google’s SMTP server credentials** to enable automated emails such as:
  - Appointment confirmations.
  - Status updates and other notifications.

### 6. Environment Variables
- Sensitive information, including:
  - API keys.
  - Database connection strings.
  - Email credentials.
- These are stored in **environment variables** to protect them from public exposure.

### 7. Version Control
- **GitHub** is used for version control, enabling:
  - Efficient management of code updates.
  - Seamless collaboration.
  - Streamlined deployment from a **Git repository**.

By ensuring all these components are properly set up, the Telemedicine backend application can be deployed efficiently, ensuring security, scalability, and a seamless user experience.
#
## Steps to Deploy the Telemedicine Application on Railway
## Deploying Telemedicine Backend on Railway  

### 1. Create a Railway Account  
Sign up for an account on [Railway](https://railway.app/) using GitHub.  

### 2. Connect GitHub Repository  
Link your GitHub account to Railway to allow access to your Telemedicine repository.  

### 3. Create a New Web Service  
- Select **"New Web Service"** on the Railway dashboard.  
- Choose your Telemedicine repository.  

### 4. Configure Environment Variables  
- Under **"Environment Variables,"** input all required environment variables, including:  
  - **MySQL connection details**  
  - **Google SMTP credentials**  
  - **IP = (hosted URL)**  

### 5. Select Build and Start Commands  
- Specify the build command:  
  ```sh
  npm install

- Set the start command
   ```
  node index.js
   ```

### 6.Set Up Custom Domain (Optional) 
* Configure a custom domain if desired.
* Set up SSL for secure data transmission.

### 7.Monitor the Deployment
* Once deployed, Railway provides a live dashboard to monitor:
   * Application logs
   * Uptime
   * Error reports

### 8. Testing and Verification
* Open the deployed URL to verify that the Telemedicine application is live and functional.
* Test endpoints and API functionality as a final step.
