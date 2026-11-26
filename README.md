# ResumeCraft – Online Resume Builder

## 1. Project Overview

ResumeCraft is a web-based resume builder application designed to help users create professional and well-structured resumes easily. It provides multiple resume templates, structured input fields, and a live preview feature that allows users to customize their resumes according to their preferences.

Users can enter their personal information, educational qualifications, work experience, technical skills, projects, certifications, and achievements. The completed resume can be downloaded in PDF or editable Word format.

The project also demonstrates the implementation of DevOps practices through an automated CI/CD pipeline using Jenkins, Maven, Docker, and Kubernetes.

## 2. Objectives

- To simplify the process of creating professional resumes.
- To provide multiple customizable resume templates.
- To generate resumes in PDF and Word formats.
- To provide a real-time resume preview.
- To retain user-entered information using browser LocalStorage.
- To implement automated build, testing, containerization, and deployment using DevOps tools.

## 3. Key Features

- **Multiple Templates:** Five different resume templates.
- **Personal Information:** Add contact details and professional summaries.
- **Education Details:** Include academic qualifications and grades.
- **Work Experience:** Add internships and professional experience.
- **Skills Management:** Include technical skills, software tools, and languages.
- **Projects and Certifications:** Highlight projects, achievements, and certifications.
- **Live Preview:** View resume changes instantly.
- **PDF Export:** Download resumes in PDF format.
- **Word Export:** Download editable Word documents.
- **LocalStorage:** Retain entered information in the browser.

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java, Spring Boot |
| Build Tool | Maven (mvnd) |
| Version Control | Git, GitHub |
| CI/CD | Jenkins |
| Containerization | Docker |
| Container Orchestration | Kubernetes |
| Runtime | Java 21 |

## 5. Application Screenshots

Add screenshots demonstrating:

- Home Page
- Resume Template Selection
- Personal Information Entry
- Resume Editing Interface
- Live Resume Preview
- PDF and Word Download

## 6. Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Java 21
- Maven or Maven Daemon (mvnd)
- Git
- Docker Desktop
- Kubernetes
- Jenkins

### Clone the Repository

```bash
git clone https://github.com/324103210204tejaswini-dev/ResumeCraft.git
```

Navigate to the project directory:

```bash
cd ResumeCraft
```

### Build the Project

```bash
mvnd clean verify
```

## 7. Running the Application

Start the Spring Boot application using:

```bash
mvnd spring-boot:run
```

Open the application in your browser:

```text
http://localhost:9090
```

## 8. DevOps Implementation

ResumeCraft uses a CI/CD pipeline to automate application building, testing, containerization, and deployment.

### DevOps Workflow

1. **Git and GitHub:** Source code is maintained in a GitHub repository.
2. **Jenkins:** Automates the CI/CD pipeline.
3. **Maven:** Builds the application and executes test cases.
4. **Docker:** Creates a Docker image of the Spring Boot application.
5. **Kubernetes:** Deploys and manages the application containers.
6. **Kubernetes Service:** Exposes the application within the cluster.

### CI/CD Pipeline

GitHub → Jenkins → Maven Build & Test → Docker Image Creation → Kubernetes Deployment → Application Running

## 9. Docker and Kubernetes Deployment

- The application is packaged into a Docker image.
- The Docker image is imported into the local Kubernetes cluster.
- Kubernetes Deployment manages two application replicas.
- Kubernetes Service exposes the application through a NodePort.
- Port forwarding can be used to access the application locally.

## 10. Future Enhancements

- User authentication and registration.
- Database integration for permanent resume storage.
- Additional resume templates.
- Cloud-based application deployment.
- Online resume sharing and public download links.

## 11. Author

**Project Name:** ResumeCraft

**Developed By:** Tejaswini

**GitHub Repository:**  
https://github.com/324103210204tejaswini-dev/ResumeCraft
