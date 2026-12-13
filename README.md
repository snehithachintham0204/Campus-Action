# Campus Action – Intelligent Circular-to-Action Management System

## Overview

Campus Action is a web-based college circular management system designed to simplify how students receive and understand institutional announcements.

Colleges frequently share circulars containing important information about events, examinations, assignments, deadlines, and other activities. Students may find it difficult to identify relevant information from lengthy announcements.

Campus Action aims to solve this problem by converting college circulars into organized, actionable information through AI-assisted processing and a centralized dashboard.

## Problem Statement

Traditional college circular management systems mainly distribute announcements without providing an efficient way to extract important details or track student-relevant activities.

This can lead to:
- Students missing important announcements.
- Difficulty identifying deadlines and action items.
- Time-consuming manual reading of lengthy circulars.
- Lack of personalized notifications.

## Proposed Solution

Campus Action provides a centralized platform where administrators and faculty can upload college circulars and students can access relevant information through an organized dashboard.

The system is designed to process circular content, extract important details, generate summaries, and identify tasks and deadlines.

## Key Features

### 1. User Authentication
- Secure user authentication.
- JWT-based authentication.
- Role-based access control.
- Separate access for administrators and students.

### 2. Circular Management
- Admin/faculty circular management.
- Upload and manage college announcements.
- Centralized circular storage and access.

### 3. AI-Assisted Circular Processing
- Extract important information from circulars.
- Generate concise summaries.
- Identify important dates and deadlines.
- Convert announcements into actionable tasks.

### 4. Student Dashboard
- View college announcements.
- Access important circular information.
- Track relevant tasks and deadlines.
- Receive organized announcement information.

### 5. Role-Based Management
- Administrators manage circular information.
- Students access relevant announcements.
- Protected backend endpoints based on user roles.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Java |
| Backend Framework | Spring Boot |
| Database | MySQL |
| Authentication | Spring Security, JWT |
| Build Tool | Maven |
| API Communication | REST API |
| Development Tools | VS Code |

## System Architecture

The application follows a frontend-backend architecture.

1. The React frontend provides the user interface.
2. The Spring Boot backend handles business logic and REST API requests.
3. Spring Security and JWT manage authentication and authorization.
4. MySQL stores application data.
5. The frontend communicates with the backend through REST APIs.

## Project Structure

```text
Campus-Action/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/
│   │   │   │       └── campusaction/
│   │   │   │           └── backend/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
└── README.md
```

*Note: This is a simplified project structure. Update it if your actual folders differ.*

## Prerequisites

Install the following before running the application:

- Java JDK
- Apache Maven
- Node.js and npm
- MySQL Server
- Visual Studio Code

## Database Configuration

1. Start your MySQL server.
2. Create the database:

```sql
CREATE DATABASE campus_action;
```

3. Configure the database username, password, and connection URL in the backend's `application.properties` file.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/campus_action
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

Use your actual database credentials.

## Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Campus-Action
```

### 2. Run the Backend

Open a terminal:

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

Backend default address:

`http://localhost:8080`

### 3. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend default address:

`http://localhost:5173`

Open the frontend URL in your browser.

## Future Enhancements

- Advanced AI-based circular classification.
- Personalized notifications based on student profiles.
- Automated deadline reminders.
- Improved task tracking and management.
- Enhanced dashboard analytics.

## Project Objective

The primary objective of Campus Action is to transform traditional college circular distribution into an intelligent, organized, and action-oriented information management system.

## Project Status

Under Development.

## Author

**Snehitha Chintham**

B.Tech – Artificial Intelligence  
Anurag University

---

*Campus Action – From Circulars to Actions.*
