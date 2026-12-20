# Employee Attendance Management System

A full-stack web application for managing employee records, recording attendance check-in and check-out, calculating work hours, and viewing attendance reports.

## Features

### Employee Management
- Add employee records through a form.
- View the employee list.
- Search for or retrieve employees by identifier.
- Filter employees by department.
- Validate employee details before submission.

### Attendance Tracking
- Record employee check-in and check-out.
- Handle attendance entries through backend API endpoints.
- Calculate work duration from check-in and check-out times.
- Determine an attendance status based on recorded work hours.

### Attendance Reports
- Retrieve attendance report data by employee and reporting month.
- View report summaries and daily attendance records through the reporting interface.

> Note: The report UI and backend response currently have a few field/parameter mismatches. Verify the monthly report flow end-to-end before relying on every displayed summary metric.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Java, Spring Boot |
| Database | MySQL |
| API | REST |
| Build tool | Maven |

## Application Structure

```text
employee_attendance_system/
├── src/                         # React frontend source
│   ├── components/              # Employee and attendance UI components
│   ├── utils/                   # API helper / client code
│   └── ...
├── springapp/                   # Spring Boot backend
│   ├── src/main/java/            # Controllers, services, repositories, models
│   ├── src/main/resources/       # Application configuration
│   └── pom.xml                   # Maven dependencies and build config
├── package.json                  # Frontend dependencies and scripts
└── README.md
```

## Main Functional Areas

- **Employee APIs:** Create and retrieve employee records.
- **Attendance APIs:** Check in, check out, and manage attendance records.
- **Report API:** Retrieve monthly attendance report information.

The backend follows a layered structure with controllers handling HTTP requests, services containing application logic, and repositories accessing stored data.

## Attendance Status Logic

The application determines status using the recorded work duration. The current project logic includes thresholds for full-day, half-day, and shorter attendance durations. Confirm the exact status labels and boundary conditions in the backend before using them as formal policy rules.

## Run Locally

### Prerequisites
- Java and Maven
- Node.js and npm
- MySQL

### 1. Configure the database

Create a MySQL database and update the database connection settings in the Spring Boot configuration file under:

`springapp/src/main/resources/application.properties`

Use your local database username and password. Do not commit credentials to a public repository.

### 2. Start the backend

From the repository root:

```bash
cd springapp
mvn spring-boot:run
```

### 3. Start the React frontend

Open another terminal at the repository root:

```bash
npm install
npm start
```

If the frontend API configuration uses a specific backend URL or port, ensure it matches the locally running Spring Boot application.

## Project Goal

This project demonstrates a full-stack employee attendance workflow, combining a React user interface, Spring Boot REST services, and MySQL persistence for employee and attendance data.
