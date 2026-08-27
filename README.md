# 🌱 AgriHelp

AgriHelp is a full-stack web application built with **React.js** and **Spring Boot**. The platform provides a user-friendly environment where users can create accounts, manage their profiles, explore hobbies/offers, save hobbies, and interact with business owners.

The application follows a client-server architecture where the React frontend communicates with the Spring Boot backend through REST APIs.

---

## 📌 Project Overview

AgriHelp is designed as a full-stack web platform with separate frontend and backend applications.

The frontend is developed using **React.js**, while the backend is developed using **Java Spring Boot**. The backend provides REST APIs, authentication, authorization, database management, email functionality, image management, and API documentation.

The project also includes:

- User registration and login
- Business registration
- JWT-based authentication
- User profile management
- Business profile management
- Hobby creation and management
- Offer creation and management
- Save/remove hobby functionality
- Password recovery
- Email integration
- Image/file upload support
- MySQL database integration
- Swagger/OpenAPI documentation
- Backend validation
- Unit and integration testing

---

# ✨ Features

## 👤 User Features

- User registration
- User login
- Secure authentication
- JWT-based authorization
- User profile management
- Update user information
- View user information
- Delete user account
- Save hobbies
- Remove saved hobbies
- View personal hobbies
- Take available tests
- Password recovery and password update

---

## 🏢 Business Features

- Business owner registration
- Business login
- Business profile management
- Update business profile
- Create offers
- Update offers
- Delete offers
- Manage hobbies/offers
- View available offers

---

## 🔐 Authentication & Security

The backend implements authentication and authorization using Spring Security and JWT.

Security-related functionality includes:

- User authentication
- Business authentication
- JWT token generation
- JWT request filtering
- Protected routes
- Guest routes
- User-specific routes
- Business-specific routes
- Password encoding support
- Spring Security configuration

The React frontend contains protected routes for different user roles.

---

# 🎨 Frontend

The frontend is developed using **React.js 17**.

### Frontend Technologies

- React 17
- React DOM
- React Router
- Axios
- Formik
- Yup
- Styled Components
- Ionic React
- React Confirm Alert
- React Native Web
- Jest
- React Testing Library
- Web Vitals
- CSS Modules

### Frontend Responsibilities

The React application handles:

- User interface
- Navigation
- User registration
- Login
- Business registration
- User dashboards
- Business dashboards
- Profile management
- Hobby pages
- Offer management
- Password recovery
- API communication
- Protected routes
- Form validation
- Loading states
- Confirmation dialogs

---

# ⚙️ Backend

The backend is developed using:

- Java
- Spring Boot
- Spring Web
- Spring Security
- Spring Data JPA
- Hibernate
- Maven
- JWT
- ModelMapper
- Bean Validation
- MySQL
- Cloudinary
- Spring Mail
- Swagger/OpenAPI

The backend provides REST APIs used by the React frontend.

---

# 🗄️ Database

The application uses **MySQL** as its relational database.

Spring Data JPA and Hibernate are used for database interaction and object-relational mapping.

The backend contains entities for areas such as:

- Users
- Business Owners
- Roles
- Categories
- Hobbies
- Locations
- Tests

Repositories and services are implemented using Spring Data JPA.

---

# 📂 Project Structure

```text
AgriHelp/
│
├── react-frontend/
│   │
│   ├── public/
│   │
│   ├── src/
│   │   ├── api/
│   │   │   ├── authentication/
│   │   │   ├── customAxiosConfig/
│   │   │   ├── hobby/
│   │   │   ├── login/
│   │   │   ├── signup/
│   │   │   ├── test/
│   │   │   └── users/
│   │   │
│   │   ├── components/
│   │   │   ├── protectedRoutes/
│   │   │   └── root/
│   │   │
│   │   ├── css/
│   │   ├── img/
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   │
│   ├── package.json
│   ├── package-lock.json
│   └── .gitignore
│
├── spring-backend/
│   │
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── backend/
│   │   │   │       └── hobbiebackend/
│   │   │   │           ├── config/
│   │   │   │           ├── filter/
│   │   │   │           ├── handler/
│   │   │   │           ├── init/
│   │   │   │           ├── model/
│   │   │   │           ├── security/
│   │   │   │           ├── service/
│   │   │   │           ├── utility/
│   │   │   │           └── web/
│   │   │   │
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   │
│   │   └── test/
│   │
│   ├── pom.xml
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── .gitignore
│
└── README.md

🏗️ Application Architecture

                         ┌─────────────────────┐
                         │        USER         │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   React Frontend    │
                         │                     │
                         │      React 17       │
                         │                     │
                         │     Port: 4200      │
                         └──────────┬──────────┘
                                    │
                                    │ REST API
                                    │ Axios
                                    ▼
                         ┌─────────────────────┐
                         │   Spring Boot API   │
                         │                     │
                         │ Java + Spring Boot  │
                         │ Spring Security     │
                         │ JWT Authentication  │
                         │ Spring Data JPA     │
                         └──────────┬──────────┘
                                    │
                         ┌──────────┴──────────┐
                         │                     │
                         ▼                     ▼
                ┌─────────────────┐   ┌─────────────────┐
                │      MySQL      │   │    Cloudinary   │
                │    Database     │   │ Image Storage   │
                └─────────────────┘   └─────────────────┘
                                   
                         ┌─────────────────────┐
                         │     SMTP / Mail     │
                         │   Email Services    │
                         └─────────────────────┘


🛠️ Technologies

| Category                 | Technology                      |
| ------------------------ | ------------------------------- |
| Frontend                 | React.js 17                     |
| Backend                  | Spring Boot 2.4.2               |
| Programming Language     | Java 11                         |
| Database                 | MySQL                           |
| ORM                      | Hibernate / JPA                 |
| API                      | REST                            |
| Authentication           | JWT                             |
| Security                 | Spring Security                 |
| HTTP Client              | Axios                           |
| Build Tool               | Maven                           |
| Frontend Package Manager | npm                             |
| API Documentation        | Swagger / OpenAPI               |
| Image Storage            | Cloudinary                      |
| Email                    | Spring Mail                     |
| Testing                  | JUnit / Spring Boot Test / Jest |
| Containerization         | Docker                          |
| Version Control          | Git                             |
| Repository               | GitHub                          |

📦 Frontend Dependencies

The frontend uses several important packages including:

React
React DOM
React Router
Axios
Axios Auth Refresh
Formik
Yup
Styled Components
Ionic React
React Confirm Alert
React Testing Library
Jest
Web Vitals
Cross Env

📦 Backend Dependencies

The Spring Boot backend includes:

Spring Boot Starter Web
Spring Boot Starter Security
Spring Boot Starter Data JPA
Spring Boot Starter Validation
Spring Boot Starter Mail
Spring Boot Actuator
Spring Boot DevTools
MySQL Connector
Springdoc OpenAPI
Swagger UI
Cloudinary
ModelMapper
JWT
Lombok
Hibernate Validator
Spring Security Test
The complete dependency configuration is available in:

spring-backend/pom.xml

💻 System Requirements

Before running the project, install the following:

Required
Java JDK 11
Node.js
npm
Maven
MySQL
Git
Optional
Docker Desktop
Visual Studio Code
IntelliJ IDEA
🚀 Installation
1. Clone the Repository
git clone https://github.com/aman123-morya/AgriHelp.git

Navigate into the project:

cd AgriHelp
🎨 Frontend Setup

Open a terminal and navigate to:

cd react-frontend

Install dependencies:

npm install

Start the React development server:

npm start

The project is configured to start on:

http://localhost:4200
⚙️ Backend Setup

Open another terminal.

Navigate to:

cd spring-backend

Build the backend:

mvn clean install

Run the Spring Boot application:

mvn spring-boot:run

The backend is configured to use port:

8080
🗄️ MySQL Setup

Install and start MySQL Server.

The application uses a MySQL database.

Create the database:

CREATE DATABASE hobbie_backend_db;

Then configure the database connection in:

spring-backend/src/main/resources/application.properties

Example:

spring.datasource.url=jdbc:mysql://localhost:3306/hobbie_backend_db
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

⚠️ Never commit real database credentials to GitHub.

🔐 Environment Configuration

The backend requires configuration for external services such as:

MySQL
Cloudinary
SMTP email
JWT

For security, sensitive values should be stored using environment variables instead of directly committing them to application.properties.

Example:

spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

cloudinary.api-key=${CLOUDINARY_API_KEY}
cloudinary.api-secret=${CLOUDINARY_API_SECRET}
cloudinary.cloud-name=${CLOUDINARY_CLOUD_NAME}

spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}

jwt.secret=${JWT_SECRET}

Create the required environment variables before running the backend.

📚 API Documentation

The backend includes Springdoc OpenAPI and Swagger UI.

After starting the Spring Boot backend, Swagger UI can be accessed through:

http://localhost:8080/swagger-ui.html

Swagger provides an interactive interface for viewing and testing the REST APIs.

🔑 Authentication Flow

The application uses JWT-based authentication.

User
 │
 ▼
Login / Registration
 │
 ▼
Spring Boot Authentication
 │
 ▼
JWT Token
 │
 ▼
React Frontend
 │
 ▼
JWT included in API requests
 │
 ▼
JWT Filter
 │
 ▼
Protected Backend API

The frontend also contains protected route components for different user types.

🛡️ Protected Routes

The React application includes protected routes for:

Guest Users
ProtectedRoutesGuest
Normal Users
ProtectedRoutesUser
Business Users
ProtectedRoutesBusiness

These routes control access to different parts of the application based on authentication and user role.

🧩 Backend Architecture

The backend is organized into multiple layers.

Controller
    ↓
Service
    ↓
Repository
    ↓
Database
Controller Layer

Handles HTTP requests and REST API endpoints.

Service Layer

Contains business logic.

Repository Layer

Handles database operations using Spring Data JPA.

Model Layer

Contains entities, DTOs, enums, and JWT models.

Security Layer

Handles authentication and authorization.

Filter Layer

Handles JWT request filtering.

Configuration Layer

Contains Spring and application configuration.

🧪 Testing

The project contains frontend and backend tests.

Frontend Tests

Navigate to:

cd react-frontend

Run:

npm test
Backend Tests

Navigate to:

cd spring-backend

Run:

mvn test

Backend tests include testing for:

Services
Controllers
User functionality
Hobby functionality
Location functionality
Category functionality
Test functionality
🐳 Docker

The backend project contains Docker-related configuration.

Docker can be used to simplify application deployment and environment setup.

If the provided Docker Compose configuration is suitable for your environment, run:

docker-compose up --build

To stop the containers:

docker-compose down
