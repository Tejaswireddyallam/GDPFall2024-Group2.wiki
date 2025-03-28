## Telemedicine Application - Group2 - Updated 03/28/2025
## 1.Project Overview
The application mainly aims to enhance telemedicine efficiency by integrating consultations, prescriptions, and medical records into a unified application, improving access, management, and security.

## 2.Tools/Services Used

### Backend
- **Node.js**: Utilized for dependency management and application execution in the backend.
- **TiDB Cloud (MySQL)**: Used for creating tables in our application and storing data related to tables.
- **Firebase**: Utilized for efficient storage and management of records, including conversation-related data.
- **Google SMTP**: For email services.

### Frontend
- **Android Studio**: Integrated development environment (IDE) for designing and developing the mobile application frontend.

### Hosting
- **Railway**: For hosting the backend application.

### Development Tools
- **GitHub**: Used for version control.
- **Visual Studio Code**: Platform used for backend project development, collaboration, and streamlined management.
- **Postman**: For API testing.
- **JUnit**: For unit testing of application components in Android Studio.

## 3.Directions to Set Up a Development Environment

### 3.1. Prerequisites
- **Visual Studio Code**: [Download Visual Studio Code](https://code.visualstudio.com/download)
- **Node.js**: [Download Node.js](https://nodejs.org/en)
- **Firebase**: [Access Firebase](https://console.firebase.google.com)
- **Java SDK**: [Download Java SDK](https://www.oracle.com/in/java/technologies/downloads/#jdk23-windows)
- **Android Studio**: [Download Android Studio](https://developer.android.com/studio/archive)
- **TiDB Cloud**: [Login to TiDB Cloud](https://auth.tidbcloud.com/login)

### 3.2. Account Creation and Credential Setup

#### Firebase
* Create a Firebase Project: Go to the Firebase Console, click "Add project," and follow the prompts.
* Download Service Account Key: Navigate to **Project Settings > Service Accounts > Generate new private key**. Save this JSON file securely.

#### Google SMTP
* Enable Less Secure Apps: Go to your Google Account settings, under "Security," enable "Less secure app access."
* Create an App Password: If using 2-Step Verification, generate an app password for your email account.

#### Railway
* Sign Up: Use your GitHub account to sign up for Railway.
* Link GitHub Repository: Connect your Telemedicine repository to Railway.

#### MySQL
- Set Up MySQL: Either use Railway's MySQL service or an external provider like AWS RDS or Google Cloud SQL. Ensure you have the connection details.

### 3.3 IDE Setup

#### Android Studio
* **Download and Install**: Visit the Android Studio website, download the latest version, and follow the installation instructions.
* **SDK Setup**: Ensure you have the necessary SDKs installed, particularly for the Android version that we are targeting (**API 34**).
* **Import Project**:
   - Open Android Studio.
   - Select "Open an existing Android Studio project."
   - Navigate to your project directory and select the `build.gradle` file.

#### Node.js with Express.js
* **Install Node.js**: Download and install Node.js from the official website.
* **IDE**: Use Visual Studio Code or any preferred IDE with Node.js support.
* **Initialize Project**:
   ```sh
   git clone <git_repo_url>
   cd Telemedicine-backend
   ```

#### Running Commands:
```sh
npm install
npm start or node server.js
```

### 4.Android Application

#### Create Android Virtual Device (AVD)
* **Create AVD**: In Android Studio, go to **Tools > AVD Manager > Create Virtual Device**.
* **Configure AVD**: Select a device definition, system image, and configure hardware settings.
* **Build and Run**:
   - Connect a physical device or use an emulator.
   - Click the "Run" button in Android Studio or use the command:
     ```sh
     ./gradlew installDebug
     ```

#### Generate APK
* Run the command to generate the APK:
   ```sh
   ./gradlew assembleDebug
   ```
* The APK will be generated in `app/build/outputs/apk/debug/`.

## 4.Directions to Run the Code for Testing

### 4.1. Run Backend Server in Visual Studio Code
- Open backend files in Visual Studio Code.
- Open a new terminal: Click on **three dots on top of Visual Studio Code > Terminal > New Terminal**.

```sh
npm install
npm run dev
```

### 4.2. Run Frontend Application in Android Studio
- Start a Virtual Device in Android Studio.
- Click "Run."

### 4.3. Run Unit Tests in Android Studio
- Navigate to the `tests` folder in Android Studio.
- Select the test to run.
- Click "Run."

## 5.Modifying the Code to Use Custom Accounts
To allow developers to use their own accounts on the specified services, follow these steps:

### Firebase
* Create a Firebase project as described above.
* Replace the existing Firebase configuration in the project with your own credentials.
   - Locate the Firebase configuration file (`google-services.json` for Android, `.env` or `config.js` for backend).
   - Update it with your project’s API key and database URL.

### Google SMTP
* Obtain your Google SMTP credentials.
* Update the `.env` file or configuration file in the backend with your email credentials:
   ```sh
   SMTP_USER=your-email@gmail.com
   SMTP_PASS=your-app-password
   ```

### TiDB Cloud (MySQL)
* Sign up for TiDB Cloud and create a new database.
* Update your database connection details in the `.env` or `config.js` file:
   ```sh
   DB_HOST=your-database-host
   DB_USER=your-database-user
   DB_PASS=your-database-password
   DB_NAME=your-database-name
   ```

### Railway Hosting
* Create a new Railway project and link your GitHub repository.
* Set environment variables in Railway’s settings to match your own database and API configurations.

After making these changes, restart the backend and frontend applications to use your custom accounts successfully.

