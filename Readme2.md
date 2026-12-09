# 3-Tier Student Management System – AWS & Jenkins CI/CD

A 3-Tier Student Management Application built using React, Spring Boot, MariaDB, AWS EC2, AWS RDS, and Jenkins. This project demonstrates application deployment, database connectivity, and CI/CD automation without Docker.

## 1. Project Overview

The application follows a 3-tier architecture:

1. **Presentation Tier:** React frontend served using Nginx.
2. **Application Tier:** Spring Boot backend running on Java 17.
3. **Database Tier:** MariaDB database hosted on AWS RDS.

Jenkins automates source-code checkout, application builds, and deployment.

## 2. Technology Stack

| Category | Technology |
|---|---|
| Frontend | React.js, Vite |
| Backend | Java 17, Spring Boot, Maven |
| Database | MariaDB |
| Cloud Platform | AWS |
| Compute | Amazon EC2 |
| Database Hosting | Amazon RDS |
| Web Server | Nginx |
| CI/CD | Jenkins |
| Version Control | Git, GitHub |
| Build Automation | Maven, npm |

## 3. Project Architecture

```text
                 Developer
                     |
                     v
                GitHub Repo
                     |
                     v
              Jenkins CI/CD
                     |
             +-------+-------+
             |               |
             v               v
        Maven Build       npm Build
             |               |
             v               v
        Spring Boot       React Build
          Backend          Frontend
             |               |
             v               v
          EC2 Instance / Deployment
             |               |
             |            Nginx
             |               |
             +-------+-------+
                     |
                     v
              Spring Boot API
                  Port 8080
                     |
                     v
               AWS RDS MariaDB
                 Port 3306
                     |
                     v
                 student_db
```

### Architecture Components

**Frontend – React and Nginx**
- Provides the user interface.
- Allows users to manage student information.
- Built using npm.
- Static production files are served by Nginx.

**Backend – Spring Boot**
- Handles application business logic.
- Provides REST APIs.
- Connects to the MariaDB database.
- Runs on port 8080.

**Database – AWS RDS**
- Stores student information.
- Uses MariaDB.
- Accessible by the backend through port 3306.
- Supports secure TLS database connections.

**CI/CD – Jenkins**
- Fetches source code from GitHub.
- Builds the backend using Maven.
- Builds the frontend using npm.
- Deploys the generated application files.
- Provides a BUILD and DESTROY pipeline operation.

## 4. Repository Structure

```text
3-Tier-Architecture-Project/
│
├── Jenkinsfile
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
└── README.md
```

## 5. Installing MariaDB on Windows

### Step 1: Download MariaDB

Visit the official MariaDB download page:

https://mariadb.org/download/

Select the Windows installer and download it.

Run the installer and follow the installation instructions.

### Step 2: Start MariaDB Service

Open Command Prompt as Administrator.

Check or start the MariaDB service:

```cmd
net start MariaDB
```

If the service is already running, Windows may report that it has already been started.

### Step 3: Secure MariaDB

Run the following command if the security script is available in your MariaDB installation:

```cmd
mysql_secure_installation
```

Follow the prompts to:
- Configure the root password.
- Remove anonymous users.
- Remove the test database.
- Disable remote root login.

## 6. Database Setup

### Step 1: Login to MariaDB

```bash
mysql -u root -p
```

Enter your root password.

### Step 2: Create the Database

```sql
CREATE DATABASE student_db;

USE student_db;
```

### Step 3: Create a Database User

Replace the example username and password with your own values.

```sql
CREATE USER 'student_user'@'localhost'
IDENTIFIED BY 'your_password';

GRANT ALL PRIVILEGES ON student_db.*
TO 'student_user'@'localhost';

FLUSH PRIVILEGES;
```

For an application connecting from a different machine, configure an appropriately restricted database account and network access rather than using the localhost-only account.

### Step 4: Create the Students Table

```sql
CREATE TABLE students (
    id BIGINT NOT NULL AUTO_INCREMENT,
    name VARCHAR(255) DEFAULT NULL,
    email VARCHAR(255) DEFAULT NULL,
    course VARCHAR(255) DEFAULT NULL,
    student_class VARCHAR(255) DEFAULT NULL,
    percentage DOUBLE DEFAULT NULL,
    branch VARCHAR(255) DEFAULT NULL,
    mobile_number VARCHAR(255) DEFAULT NULL,
    PRIMARY KEY (id)
) ENGINE=InnoDB
DEFAULT CHARSET=latin1;
```

## 7. Importing an SQL File

If you already have a SQL backup file, open Command Prompt and run:

```cmd
mysql -u student_user -p student_db < "C:\path\to\student_db.sql"
```

Replace the file path with the actual location of your SQL file.

### Verify Database Import

Login:

```bash
mysql -u student_user -p
```

Run:

```sql
SHOW DATABASES;

USE student_db;

SHOW TABLES;

SELECT * FROM students;
```

## 8. AWS Deployment Architecture

### EC2 Instance

The EC2 instance hosts the application services.

Required software:
- Java 17
- Maven
- Node.js and npm
- Nginx
- Git
- Jenkins (if Jenkins runs on this instance)

### AWS RDS Configuration

Create an Amazon RDS MariaDB instance.

Example configuration:

| Setting | Value |
|---|---|
| Database Engine | MariaDB |
| Database Name | student_db |
| Port | 3306 |
| Username | Your configured DB user |
| Endpoint | Your RDS endpoint |
| Region | us-east-2 |

Configure the RDS security group to allow inbound port 3306 from the backend EC2 security group.

Do not expose the database publicly unless there is a specific requirement.

### TLS Configuration for RDS

Download the AWS RDS CA bundle on the backend EC2 instance:

```bash
sudo mkdir -p /etc/ssl/certs/rds

sudo curl -fL \
https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem \
-o /etc/ssl/certs/rds/global-bundle.pem
```

Configure the JDBC connection URL in Spring Boot:

```properties
spring.datasource.url=jdbc:mariadb://YOUR_RDS_ENDPOINT:3306/student_db?sslMode=verify-full&serverSslCert=/etc/ssl/certs/rds/global-bundle.pem
```

Keep the database username and password configured securely. Never commit actual database passwords to GitHub.

## 9. Jenkins CI/CD Pipeline

Jenkins automates the application build and deployment process.

### Pipeline Stages

1. Git Checkout – Pulls the source code from GitHub.
2. Backend Build – Builds the Spring Boot application using Maven.
3. Frontend Build – Installs npm dependencies and creates production files.
4. Backend Deployment – Copies the generated JAR and restarts the backend service.
5. Frontend Deployment – Copies the React production files to the Nginx web directory.
6. Destroy – Stops the application service and removes deployed application files.

### Jenkinsfile

The Jenkinsfile uses a BUILD/DESTROY parameter to select the operation.

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'ACTION',
            choices: ['BUILD', 'DESTROY'],
            description: 'Select pipeline operation'
        )
    }

    stages {

        stage('Git Checkout') {
            when {
                expression { params.ACTION == 'BUILD' }
            }
            steps {
                git branch: 'main',
                    url: 'https://github.com/Om-Kute/3-Tier-Architecture-Project.git'
            }
        }

        stage('Backend Build') {
            when {
                expression { params.ACTION == 'BUILD' }
            }
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Frontend Build') {
            when {
                expression { params.ACTION == 'BUILD' }
            }
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Deploy Backend') {
            when {
                expression { params.ACTION == 'BUILD' }
            }
            steps {
                sh '''
                    sudo systemctl stop student-backend || true
                    sudo mkdir -p /opt/student-app/backend
                    sudo cp backend/target/*.jar /opt/student-app/backend/app.jar
                    sudo systemctl start student-backend
                '''
            }
        }

        stage('Deploy Frontend') {
            when {
                expression { params.ACTION == 'BUILD' }
            }
            steps {
                sh '''
                    sudo mkdir -p /var/www/student-app
                    sudo rm -rf /var/www/student-app/*
                    sudo cp -r frontend/dist/* /var/www/student-app/
                '''
            }
        }

        stage('Destroy') {
            when {
                expression { params.ACTION == 'DESTROY' }
            }
            steps {
                sh '''
                    sudo systemctl stop student-backend || true
                    sudo rm -rf /opt/student-app/backend
                    sudo rm -rf /var/www/student-app
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline ${params.ACTION} completed successfully"
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
```

**Note:** Configure the `student-backend` systemd service, Nginx, and the Jenkins user's deployment permissions before running this pipeline. This example assumes Jenkins runs on the application EC2 instance. For a separate Jenkins server, configure SSH-based deployment.

The DESTROY operation removes application files and stops the backend service. It does not delete EC2, RDS, or database records.

## 10. Running the Application

### Backend

Build the backend:

```bash
cd backend

mvn clean package -DskipTests
```

Run the generated JAR:

```bash
java -jar target/student-registration-backend-0.0.1-SNAPSHOT.jar
```

The backend runs on:

```text
http://localhost:8080
```

### Frontend

Build the frontend:

```bash
cd frontend

npm install

npm run build
```

The production files are generated in the `dist` directory.

Nginx serves these files after deployment.

## 11. Verification

Check backend service:

```bash
sudo systemctl status student-backend
```

Check Nginx:

```bash
sudo systemctl status nginx
```

Check backend port:

```bash
sudo ss -tulnp | grep 8080
```

Check frontend access:

```bash
curl -I http://localhost
```

Check database connectivity from the backend application and verify that student records can be created and retrieved.

## 12. Important Security Practices

- Do not commit database passwords or private keys to GitHub.
- Use TLS for the RDS database connection.
- Restrict RDS access to the backend security group.
- Use IAM roles where applicable.
- Restrict Jenkins permissions and credentials.
- Do not expose MariaDB port 3306 to the entire internet.
- Keep application and operating-system packages updated.

## 13. Learning Outcomes

Through this project, I practiced:

- Deploying a 3-tier application on AWS.
- Configuring EC2 and RDS connectivity.
- Connecting Spring Boot with MariaDB.
- Configuring TLS for database communication.
- Building React and Spring Boot applications.
- Configuring Nginx as a frontend web server.
- Automating builds and deployment using Jenkins.
- Implementing BUILD and DESTROY pipeline operations.
- Managing source code with Git and GitHub.

## 14. Author

**Om Kute**

GitHub: https://github.com/Om-Kute

LinkedIn: https://www.linkedin.com/in/om-kute-19b119270/

---

If you find this project useful, feel free to explore the repository and share your feedback!
