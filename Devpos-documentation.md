# Table of Contents

1. [Current Pipeline](#current-pipeline)
2. [Step-by-Step Guide for Setting Up New Server](#step-by-step-guide-for-setting-up-new-server)
   1. [Create New Server](#1-create-new-server)
   2. [Install Docker](#2-install-docker)
   3. [Install Docker-Compose](#3-install-docker-compose)
   4. [Install GitHub Self-Hosted Runner](#4-install-github-self-hosted-runner)
   5. [Copy Database from Old Instance](#5-copy-database-from-old-instance)
3. [Server Logs and Monitoring](#server-logs-and-monitoring)
   1. [View Running Containers](#1-view-running-containers)
   2. [View Logs](#2-view-logs)
4. [Overview of Available Dockerfiles](#overview-of-available-dockerfiles)
   1. [Dockerfile](#dockerfile)
   2. [Dockerfile_frontend](#dockerfile_frontend)
   3. [Dockerfile_frontend_with_tls](#dockerfile_frontend_with_tls)
   4. [Dockerfile_test](#dockerfile_test)
5. [Building and Running the Application Locally](#building-and-running-the-application-locally)
   1. [Clone the Repository](#1-clone-the-repository)
   2. [Build the Docker Image](#2-build-the-docker-image)
   3. [Run the Application](#3-run-the-application)
6. [Running Tests Locally](#running-tests-locally)
   1. [Build the Test Image](#1-build-the-test-image)
   2. [Run the Tests](#2-run-the-tests)
7. [Additional Considerations](#additional-considerations)
   1. [Frontend Development](#frontend-development)
   2. [Environment Variables](#environment-variables)
   3. [Database Setup](#database-setup)
8. [Accessing the Application](#accessing-the-application)
9. [Stopping the Services](#stopping-the-services)
10. [Troubleshooting](#troubleshooting)
    1. [Logs](#logs)
    2. [Interactive Shell](#interactive-shell)
11. [Further Resources](#further-resources)

### Current pipe line
The project uses a CI/CD pipeline to automate builds, tests, and deployments via GitHub Actions. The configuration is stored in the workflow file: [docker-build-push-redeploy.yml](https://github.com/Brain-up/brn/blob/master/.github/workflows/docker-build-push-redeploy.yml).

The pipeline handles Docker image builds, pushing to a registry, and redeploying instances when changes are detected.

### Step-by-Step Guide for Setting Up New Server
Follow these steps to set up a new server:  

#### 1. Create New Server
- Server Name: brain-up-new  
- Configuration: Ubuntu 22.04, 512MB Memory, 20GB SSD, 1CPU  

#### 2. Install Docker
```bash
sudo apt update
sudo apt install docker.io
```

#### 3. Install Docker-Compose
```bash
sudo apt install docker-compose
```

#### 4. Install GitHub Self-Hosted Runner
- Register the runner with label **selectel** (*or some other provider that was used*)  
- Refer to [GitHub’s runner documentation](https://docs.github.com/en/actions/hosting-your-own-runners) for setup instructions  

#### 5. Copy Database from Old Instance
- Investigate the current database migration process to ensure all data is transferred accurately  

#### 6. Register New Domain Name
- Create and configure the domain name for the new server  

#### 7. Create Pipelines for New Instance Deployment
- Ensure that new pipeline steps are set up to deploy to the newly created server  
- Ensure the configuration for Docker and deployment variables is updated accordingly  

#### 8. Verify Deployment
- Use the **docker ps -a** command to check running containers  
- Review logs with **docker logs brn**  

### Server Logs and Monitoring

For debugging and checking the application state:

#### 1. View Running Containers
```bash
docker ps -a
```

#### 2. View Logs
```bash
docker logs brn
```

### Overview of Available Dockerfiles
The repository contains several Dockerfiles, each serving a specific purpose:  
- **Dockerfile:** This is the primary Dockerfile used for building the main application image. It sets up the environment and installs necessary dependencies ￼
- **Dockerfile_frontend:** Tailored for building the frontend component of the application  
- **Dockerfile_frontend_with_tls:** Similar to Dockerfile_frontend but includes configurations for TLS (Transport Layer Security), ensuring secure data transmission  
- **Dockerfile_test:** Designed for running tests, setting up an environment suitable for executing the project’s test suite  

### Building and Running the Application Locally
To run the application locally, follow these steps:

#### 1.	Clone the Repository
Begin by cloning the repository to your local machine:
```bash
git clone https://github.com/Brain-up/brn.git
cd brn
```

#### 2.	Build the Docker Image
Use the primary Dockerfile to build the application image:
```bash
docker build -t brain-up-app .
```

This command reads the Dockerfile in the current directory, installs dependencies, and sets up the application environment.  

#### 3.	Run the Application
After building the image, run it as a container:
```bash
docker run -p 8080:8080 brain-up-app
```

This maps port 8080 of the container to port 8080 on your local machine, allowing you to access the application at http://localhost:8080.

### Running Tests Locally
To execute the project’s test suite:

#### 1.	Build the Test Image
Use the Dockerfile_test to create a testing environment:
```bash
docker build -f Dockerfile_test -t brain-up-test .
```

#### 2.	Run the Tests
Execute the tests using the built image:

```bash
docker run --rm brain-up-test
```

The --rm flag ensures that the container is removed after the tests have completed.

### Additional Considerations

#### Frontend Development
If you’re focusing on frontend development and need to build the frontend image:
```bash
docker build -f Dockerfile_frontend -t brain-up-frontend .
```

For a secure TLS-enabled frontend setup:
```bash
docker build -f Dockerfile_frontend_with_tls -t brain-up-frontend-tls .
```

#### Environment Variables
Ensure that any required environment variables are set. You can define them in a .env file or pass them directly when running the container:
```bash
docker run --env-file .env -p 8080:8080 brain-up-app
```

#### Database Setup
The application requires a PostgreSQL database. It’s recommended to use Docker Compose to set up both the application and the database services:  
##### 1. Create a docker-compose.yml File
Define the services, networks, and volumes in this file to streamline the setup process.

##### 2. Start the Services:
```bash
docker-compose up --build
```

This command builds and starts both the application and database containers.

### Accessing the Application

Once the application is running, access it via your web browser at http://localhost:8080. Ensure that the backend and frontend are correctly configured to communicate with each other.

### Stopping the Services
To stop the running containers:
```bash
docker-compose down
```

This command stops and removes all containers defined in the docker-compose.yml file.

### Troubleshooting
#### Logs
View logs for a specific container:
```bash
docker logs <container_name>
```

#### Interactive Shell
Access an interactive shell within a running container:
```bash
docker exec -it <container_name> /bin/bash
```

### Additional Resources
- Docker Documentation: For comprehensive information on Docker commands and best practices, refer to the [official Docker documentation](https://docs.docker.com/).
- Docker Compose: Learn more about Docker Compose and its features in the [Docker Compose documentation](https://docs.docker.com/compose/).
