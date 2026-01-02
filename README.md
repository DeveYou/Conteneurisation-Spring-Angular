# Smart House Project

A comprehensive Smart Home management application built with a separate backend and frontend architecture, fully containerized for easy deployment.

## 🚀 Technology Stack

### Backend
- **Framework**: Spring Boot 3.1.5
- **Language**: Java 17
- **Database**: MySQL 8.0
- **Build Tool**: Maven

### Frontend
- **Framework**: Angular 14
- **Styling**: Bootstrap 5, PrimeNG 14, Tailwind CSS
- **Build Tool**: NPM

### Infrastructure
- **Containerization**: Docker
- **Orchestration**: Docker Compose

## 📋 Prerequisites

Before you begin, ensure you have the following installed on your machine:
- [Docker Desktop](https://www.docker.com/products/docker-desktop) (includes Docker Compose)
- Git

## 🛠️ Getting Started

Follow these steps to get the project up and running:

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd smarthouse
    ```

2.  **Start the application**
    Run the following command in the root directory to build and start all services:
    ```bash
    docker-compose up --build
    ```
    *Note: The initial build might take a few minutes as it downloads dependencies and Docker images.*

3.  **Verify the services**
    Once the logs show that the applications have started, you can access the following components:

    | Service | URL | Description |
    |Str|---|---|
    | **Frontend** | [http://localhost:80](http://localhost:80) | The main user interface |
    | **Backend API** | [http://localhost:8085](http://localhost:8085) | Spring Boot REST API |
    | **PHPMyAdmin** | [http://localhost:8081](http://localhost:8081) | Database management interface |

## 📂 Project Structure

- **`Smart_Home_back/`**: Contains the Spring Boot backend source code, `Dockerfile`, and `pom.xml`.
- **`smartHome-front/`**: Contains the Angular frontend source code, `Dockerfile`, and `package.json`.
- **`docker-compose.yml`**: Defines the services (mysql, backend, frontend, phpmyadmin) and their configurations.

## 🔧 Troubleshooting

- **Database Connection Issues**: If the backend fails to connect to the database on startup, Docker Compose is configured with a healthcheck to wait for MySQL. However, if it persists, try restarting the containers:
    ```bash
    docker-compose down
    docker-compose up
    ```
- **Port Conflicts**: Ensure ports `80`, `8085`, `3306`, and `8081` are not being used by other applications on your system.

## 👥 Authors

- **Youssef** - *Initial work*
