# Employee Management System - CI/CD Project

## Project Overview
A Spring Boot application to manage employee records using MySQL.
Automated build, testing, Docker image creation, and Kubernetes deployment
using Jenkins.

## Technologies Used
- Java 21
- Spring Boot
- Maven
- MySQL
- Docker
- Jenkins
- Kubernetes
- Minikube
- Linux (Ubuntu WSL)

## CI/CD Pipeline
1. Build application using Maven.
2. Run tests.
3. Package the application.
4. Build Docker image.
5. Load Docker image into Minikube.
6. Deploy application to Kubernetes.
7. Verify deployment using Kubernetes commands.

## Kubernetes Deployment
- Deployment: employee-deployment
- Replicas: 2
- Service: employee-service
- Service Type: NodePort
- Container Port: 8081

## REST API
- GET 
- PUT
- POST
- DELETE

## Result
Successfully automated application deployment through Jenkins
and verified the application running on Kubernetes.
