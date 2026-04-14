# Social App Nginx Gateway
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat\&logo=docker\&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat\&logo=nginx\&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat\&logo=django\&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-Django%20REST-red)


Nginx reverse proxy gateway for the **[social-app-microservice](https://github.com/DrashtiJaviya96/social-app-microservice)** project.

## Overview

This project showcases  how to introduce an API Gateway layer in a microservices architecture using Nginx.

* Nginx acts as a traffic controller
* Routes requests based on URL path
* Backend services remain independent
## Architecture
<img width="1926" height="1463" alt="social-app-microservice" src="https://github.com/user-attachments/assets/b47740a8-027a-47f0-a750-94880b9f2dd7" />


## Tech Stack

* Nginx
* Docker & Docker Compose
* Python Django-based backend services

## Run

```bash
git clone https://github.com/DrashtiJaviya96/social-app-microservice.git
git clone https://github.com/DrashtiJaviya96/social-app-nginx-gateway.git

cd social-app-nginx-gateway
docker compose up --build
```

## Test

* Health:

  http://localhost:8080/healthz

* Users & Posts API(via gateway):

  http://localhost:8080/users/api/v1/users/
  
  http://localhost:8080/posts/api/v1/posts/
  
* Access Swagger docs directly:

  http://localhost:8080/users/api/docs/
  
  http://localhost:8080/posts/api/docs/
  
  Note: Swagger UI is exposed through the gateway for demonstration of routed API documentation.
  
## 🔗 Related Project

Backend microservices:
https://github.com/DrashtiJaviya96/social-app-microservice

## Key Concepts

* API Gateway pattern
* Reverse proxy with Nginx
* Microservice routing
* Docker container networking
* Health checks

